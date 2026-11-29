# Clash Verge DNS/IPv6 hardening and fixed AI routing

Use this runbook on desktop clients running **Clash Verge / Clash Verge Rev (mihomo core)** when:

- exit IP checks show the expected overseas node, yet [ipleak.net](https://ipleak.net) reports domestic ISP DNS servers (DNS leak);
- the client host has a domestic global IPv6 address that may bypass an IPv4-only proxy or leak on dual-stack sites;
- sensitive overseas services (such as Claude) should stay pinned to a single manual exit node instead of switching via `url-test` or `load-balance`.

Because subscription refreshes overwrite downloaded profile YAML, persist these overrides in Clash Verge's **Global Extend Script** (`订阅` -> `全局扩展脚本`).

## Client prerequisites

1. **Disable IPv6 in Clash Verge**: `设置` -> `Clash 设置` -> turn off **IPv6**.
2. **Enable TUN mode**: `设置` -> `系统设置` -> turn on **TUN 模式** (install Service Mode if prompted) so browsers, desktop apps and CLI tools share one routing stack.
3. **Use Rule mode**: keep Clash Verge in **规则模式（Rule）**.
4. **Disable browser Secure DNS bypass**: in Chrome (`chrome://settings/security`), turn off custom Secure DNS (DoH) if it bypasses Clash.

## Global Extend Script

Open Clash Verge -> `订阅` -> right-click `全局扩展脚本` -> `编辑`, paste the script below, and save:

```javascript
function main(config) {
  // 1. Force IPv6 off to prevent domestic ISP IPv6 leaks.
  config["ipv6"] = false;

  // 2. Override DNS completely so overseas queries do not leak to domestic ISP resolvers.
  config["dns"] = {
    enable: true,
    ipv6: false,
    "enhanced-mode": "fake-ip",
    "fake-ip-range": "198.18.0.1/16",
    "fake-ip-filter": [
      "*.lan",
      "*.local",
      "localhost.ptlogin2.qq.com",
      "+.msftconnecttest.com",
      "+.msftncsi.com",
      "time.*.com",
      "ntp.*.com",
      "+.stun.*.*",
      "+.stun.*.*.*",
    ],
    "respect-rules": true,
    "default-nameserver": ["223.5.5.5", "119.29.29.29"],
    "proxy-server-nameserver": ["223.5.5.5", "119.29.29.29"],
    "direct-nameserver": ["223.5.5.5", "119.29.29.29"],
    nameserver: [
      "https://1.1.1.1/dns-query",
      "https://8.8.8.8/dns-query",
    ],
  };

  // 3. Create a dedicated manual select group for Claude (no url-test / load-balance).
  const claudeGroup = {
    name: "Claude",
    type: "select",
  };
  const proxyNames = (config.proxies || []).map((p) => p.name);
  const providerNames = Object.keys(config["proxy-providers"] || {});
  if (proxyNames.length > 0) claudeGroup.proxies = proxyNames;
  if (providerNames.length > 0) claudeGroup.use = providerNames;

  config["proxy-groups"] = config["proxy-groups"] || [];
  config["proxy-groups"].unshift(claudeGroup);

  // 4. Pin Claude, verification and billing domains to the same fixed exit group.
  const claudeRules = [
    "DOMAIN-SUFFIX,claude.ai,Claude",
    "DOMAIN-SUFFIX,anthropic.com,Claude",
    "DOMAIN-SUFFIX,claude.com,Claude",
    "DOMAIN-SUFFIX,claudeusercontent.com,Claude",
    "DOMAIN-SUFFIX,challenges.cloudflare.com,Claude",
    "DOMAIN-SUFFIX,hcaptcha.com,Claude",
    "DOMAIN-SUFFIX,stripe.com,Claude",
    "DOMAIN-SUFFIX,statsigapi.net,Claude",
  ];
  config.rules = [...claudeRules, ...(config.rules || [])];

  return config;
}
```

### Scope and optional extensions

- **Applies across subscriptions**: because this is the Global Extend Script, switching to another subscription automatically applies the IPv6, DNS and `Claude` group overrides. After switching subscriptions, re-select the target fixed node inside the `Claude` group.
- **Explicit target IP routing**: domain rules do not match raw IP destinations. To pin or bypass a specific IP (for example a relay or self-hosted panel at `203.0.113.10`), add one line to `claudeRules`:
  - Route through the fixed `Claude` node: `"IP-CIDR,203.0.113.10/32,Claude,no-resolve"`
  - Bypass proxy directly: `"IP-CIDR,203.0.113.10/32,DIRECT,no-resolve"`
- **Chained landing node (`dialer-proxy`)**: if the daily relay node has a high-risk shared IP, add a clean dedicated landing proxy in `config.proxies` with `dialer-proxy: "<RELAY_NODE_NAME>"` and select that landing node in the `Claude` group.

## Apply and pin node

1. Reload the active profile in Clash Verge so the script takes effect.
2. Open `代理` -> find the top `Claude` group -> manually select one fixed single node in a supported region (never select an auto/fallback/load-balance group).
3. Open `连接` -> close all existing connections, then restart the browser to flush cached sockets and DNS entries.

## Acceptance

Verify all four checks in a standard browser (Chrome, Safari or Edge):

1. **[claude.ai/cdn-cgi/trace](https://claude.ai/cdn-cgi/trace)**: `ip=` matches the pinned proxy IPv4 (never a domestic IPv6), `loc=` is a supported region, and `colo=` matches the exit geography.
2. **[ipleak.net](https://ipleak.net)**: IPv6 test is unreachable, WebRTC shows only the proxy IPv4 (local address hidden by mDNS), and **DNS Addresses** lists only overseas DNS servers matching the exit region with zero domestic ISP DNS hits.
3. **[ping0.cc](https://ping0.cc) / [ippure.com](https://ippure.com)**: confirm low risk score, native geolocation and low sharing count (prefer dedicated self-hosted VPS or clean static ISP over crowded shared relays).
4. **Domestic regression**: confirm common mainland China sites still open quickly via `DIRECT`.

## Rollback

Restore the previous Global Extend Script (or clear it and reload the subscription), close active connections in Clash Verge, and re-test [ipleak.net](https://ipleak.net) and mainland connectivity.
