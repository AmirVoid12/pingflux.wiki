# Troubleshooting

## `Cannot open ICMP socket — permission denied`

Your user is not allowed to open an ICMP socket. Pick one fix:

```bash
# 1) allow unprivileged ping for all groups
sudo sysctl -w net.ipv4.ping_group_range="0 2147483647"

# 2) give node the raw socket capability
sudo setcap cap_net_raw+ep $(which node)

# 3) run as root
sudo node app.js
```

Check the current range with `cat /proc/sys/net/ipv4/ping_group_range`. The default `1 0` means nobody is allowed.

## `Cannot open ICMP socket — permission denied` on macOS

macOS allows unprivileged ICMP sockets, so a refusal means something blocks them: an App Sandbox, a container, or a security / firewall tool. Run outside the sandbox, or as root (then a raw socket is used).

## `ping` is not supported on this platform

`ping (ICMP) is supported on Linux, macOS and Windows only`: you are on another OS such as FreeBSD. The other protocols still work.

## macOS: `npm install` fails while compiling

The Xcode Command Line Tools are missing or outdated. Run `xcode-select --install`, then `npm install` again. Prebuilt binaries exist for `darwin-arm64` and `darwin-x64`, so a compile is only needed on other combinations.

## `ERR_BIND_INTERFACE_FAILED:<errno>`

The `interface` option of [[Ping-API]] failed. `ENXIO` (macOS) or `ENODEV` (Linux) means no interface has that name: list yours with `ifconfig` (macOS) or `ip link` (Linux). `EPERM` on Linux means kernel older than 5.7 without `CAP_NET_RAW`.

## `ERR_INTERFACE_UNSUPPORTED`

`interface` was used on Windows, where binding a ping to an interface is not supported.

## macOS: `interface` is set but the packet still takes the VPN

A VPN that uses `includeAllNetworks` overrides socket-level interface binding. This is Apple behaviour, not a pingflux bug.

## `Failed to load native ICMP addon`

The compiled `.node` file was not found or could not be loaded.

- Check that `gcc`, `make` and `python3` are installed
- Rebuild: `npx node-gyp rebuild`
- On Alpine (musl), a glibc prebuilt binary will not load. Build from source.

## `DNS lookup failed: ENOTFOUND`

The hostname given to `ping` could not be resolved. Check the spelling and your resolver. IP addresses skip the lookup.

## `ERR_TIMEOUT`

No echo reply arrived within 2000 ms. Common reasons:

- The host blocks ICMP (many cloud firewalls do)
- Packet loss or the host is down
- A firewall on your machine drops outgoing ICMP

Compare with the system tool:

```bash
ping -c 3 1.1.1.1
```

## `ERR_SEND_FAILED:101` or `:113`

On Linux `101` is network unreachable and `113` is no route to host. On macOS the numbers differ (`51` and `65`); the message names the errno, for example `EHOSTUNREACH`. Check your network connection and routes.

## `ping` works in the terminal but not in pingflux

On Linux the system `ping` binary usually has the `cap_net_raw` capability or the setuid bit set, so it works for normal users. Node does not. Use one of the fixes in the first section.

## Inside Docker

Containers often drop `NET_RAW`. Add it back:

```bash
docker run --cap-add=NET_RAW your-image
```

Or allow unprivileged ping inside the container:

```bash
docker run --sysctl net.ipv4.ping_group_range="0 2147483647" your-image
```
