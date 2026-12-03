# Secure SSH Connection (Post-Quantum, Net::SSH)

Load this recipe whenever the task writes or changes the `ssh:` block of a Kamal config, hardens or migrates a server's SSH daemon, changes the SSH algorithms a deployment relies on, or the user reports that Kamal cannot connect to a hardened server.

Kamal connects through **Net::SSH** (Ruby), not through the system `ssh`. Net::SSH has its own, shorter algorithm list. That list decides what Kamal can negotiate, and it can lag behind OpenSSH by years.

## Hard rules

1. **Never lower the server's cryptography because Net::SSH cannot keep up.** Do not suggest, generate or re-enable legacy algorithms to make a Kamal connection work: `diffie-hellman-group1-sha1`, `diffie-hellman-group14-sha1`, `diffie-hellman-group-exchange-sha1`, `ssh-rsa` (SHA-1) host or user keys, `ssh-dss`, CBC ciphers, `hmac-sha1`, `hmac-md5`, `none`. Do not put a classical key exchange back on a server that was moved to a post-quantum one, and do not leave a server on its old algorithms "until Kamal supports the new ones". If Net::SSH cannot do what the server requires, change **how Kamal connects** (below), never the server's policy.
2. **Check Net::SSH support again every time. Never answer from memory or from an earlier session.** Net::SSH is expected to gain post-quantum key exchange, so a "not supported" conclusion goes stale. Run both checks:
   - **What Kamal will actually use.** Locally: `ruby -rnet/ssh -e 'puts Net::SSH::Version::STRING; k = Net::SSH::Transport::Algorithms::ALGORITHMS[:kex]; puts k.grep(/mlkem|sntrup/).inspect; puts "pq=#{k.any? { |x| x =~ /mlkem|sntrup/ }}"'` (run it with the host Ruby that runs `kamal`; Kamal is not run through `dip`). In CI that installs Kamal fresh (`gem install kamal`), the newest allowed `net-ssh` is used, so run the same check there, or read the resolved version from the lockfile.
   - **What exists upstream now.** Read the current net-ssh releases and changelog (https://github.com/net-ssh/net-ssh/releases, https://rubygems.org/gems/net-ssh/versions) and the ML-KEM pull request (https://github.com/net-ssh/net-ssh/pull/1005) to see whether it has been merged and released, and which `net-ssh` version Kamal's gemspec allows. Search with generic terms only; never put hostnames, IPs or project names into a search.
   - "Supports post-quantum key exchange" means `mlkem768x25519-sha256` (preferred, NIST ML-KEM) or `sntrup761x25519-sha512@openssh.com` appears in the effective kex list of the exact Net::SSH version Kamal will run. Record the Net::SSH version, the result and the date in the project's deployment doc.
3. **Supported -> connect directly.** Use a Net::SSH version that offers a post-quantum key exchange, leave `proxy_command` out, and keep the server policy post-quantum-only for key exchange.
4. **Not supported -> `ssh.proxy_command`.** Make Kamal reach the server through the system OpenSSH client, which already does post-quantum key exchange, instead of negotiating itself:

   ```yaml
   # config/deploy.<destination>.yml
   ssh:
     user: root
     proxy_command: "ssh -o KexAlgorithms=mlkem768x25519-sha256 -o StrictHostKeyChecking=yes -p <NEW_SSHD_PORT> -W 127.0.0.1:22 root@%h"
   ```

   - `proxy_command` is passed to `Net::SSH::Proxy::Command`; `%h` and `%p` are the target host and port. `ssh.proxy` (jump host) is **not** a substitute: it uses Net::SSH's own jump implementation and negotiates classically.
   - The system `ssh` must be a build that offers `mlkem768x25519-sha256` (OpenSSH 10.0 or newer; check `ssh -Q kex`). Pin `-o KexAlgorithms=...` so the connection **fails closed** instead of silently falling back to a classical exchange.
   - The preferred shape needs no second server: a modern `sshd` runs on its own port and is the only SSH service reachable from the internet; the legacy `sshd` on port 22 is bound to `127.0.0.1` only. `-W 127.0.0.1:22` tunnels Net::SSH's session to the server's own loopback sshd, so every byte on the wire sits inside a post-quantum-protected outer connection. The new `sshd` needs `AllowTcpForwarding` limited to that target (`PermitOpen 127.0.0.1:22`, ideally in a `Match User` block for the deploy user).
   - Say plainly what this protects: the outer connection has post-quantum key exchange, so recorded traffic cannot be unwrapped later with a quantum computer; the inner Net::SSH session is still classical but only exists inside that tunnel. Do not call it end-to-end post-quantum authentication, and do not claim more.
   - Verify on a non-production destination first (`kamal config -d <destination>`, then a harmless command such as `kamal app details`). Never change the production SSH daemon or port 22 as part of writing the config; use the soft-migration flow of the SSH Security Skill below.
   - GitHub Actions and other CI: the runner's OpenSSH may be too old for ML-KEM (check `ssh -V` and `ssh -Q kex` in the workflow). If it cannot do it, say so and install a suitable OpenSSH in the job or report the gap; do not weaken the server to make CI pass.
5. **Re-check later.** When Net::SSH ships post-quantum support, the proxy command should be removed in favour of a direct connection. Add a dated note in the deployment doc ("re-check Net::SSH on <date or next Kamal/net-ssh bump>") and repeat rule 2 on every deployment-setup task and every Kamal or `net-ssh` upgrade.

## Verify the connection with the SSH Security Skill

Whenever the SSH connection, the server's `sshd` configuration, or the algorithms Kamal uses are in scope, tell the user to use the **SSH Security Skill** to check that the connection is secure:

https://github.com/kalashnikovisme/ssh-security-skill

It audits the server read-only by default (supported versus actually negotiated algorithms, post-quantum readiness, access policy, exposure) and plans safe migrations without breaking Kamal, Net::SSH, SSHKit, Capistrano or CI. Offer it after writing or changing the `ssh:` block, and before any change to a production SSH daemon. Do not reproduce its work here; do not read private keys, `authorized_keys` or `known_hosts` yourself.
