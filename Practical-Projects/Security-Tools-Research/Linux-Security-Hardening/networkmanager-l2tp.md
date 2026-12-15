# NetworkManager-L2TP

## Overview

**NetworkManager-L2TP** is a NetworkManager VPN plugin that provides support for Layer 2 Tunneling Protocol (L2TP) connections, commonly combined with IPsec encryption.

It allows Linux desktop users to configure and manage L2TP/IPsec VPN connections through the NetworkManager graphical interface or command-line tools.

It is commonly used to connect Linux workstations to VPN gateways that provide L2TP/IPsec remote access.

## Purpose and Use Cases

NetworkManager-L2TP is used to:

- Configure L2TP/IPsec VPN connections on Linux desktops.
    
- Connect workstations to remote private networks.
    
- Manage VPN connections through NetworkManager.
    
- Configure authentication settings.
    
- Integrate L2TP with IPsec encryption.
    
- Manage VPN connection profiles through a graphical interface.
    
- Connect to compatible enterprise VPN gateways.
    

## Understanding L2TP and IPsec

### Layer 2 Tunneling Protocol (L2TP)

L2TP is a tunneling protocol that transports network traffic through a tunnel.

L2TP itself does not provide encryption or strong confidentiality protection.

### IPsec

IPsec provides encryption, integrity protection, and authentication for network traffic.

When L2TP is combined with IPsec, IPsec protects the L2TP communication.

### L2TP/IPsec

A common L2TP/IPsec arrangement works as follows:

1. The VPN client establishes an IPsec security association with the VPN gateway.
    
2. IPsec protects the L2TP communication.
    
3. An L2TP tunnel is established.
    
4. PPP authentication and network configuration take place.
    
5. The client receives the network settings required for the VPN connection.
    

## Main Components

|Component|Purpose|
|---|---|
|NetworkManager|Manages network connections on the Linux workstation.|
|NetworkManager-L2TP|Provides L2TP VPN support to NetworkManager.|
|strongSwan or another supported IPsec implementation|Provides IPsec security functionality.|
|xl2tpd|Provides L2TP functionality in supported configurations.|
|PPP|Handles point-to-point link configuration and authentication.|
|VPN Gateway|Terminates the remote VPN connection.|

The exact components depend on the distribution, package version, and selected IPsec backend.

## Installation

### Ubuntu and Debian

A common installation workflow is:

```
# Update package information
sudo apt update

# Install NetworkManager L2TP plugin
sudo apt install network-manager-l2tp

# Install the GNOME configuration interface
sudo apt install network-manager-l2tp-gnome
```

The GNOME package is relevant to GNOME desktop environments. Other desktop environments may use different configuration interfaces.

### Kali Linux

```
sudo apt update

sudo apt install network-manager-l2tp network-manager-l2tp-gnome
```

Install and configure an appropriate IPsec implementation if it is not already present.

For a strongSwan-based setup:

```
sudo apt install strongswan
```

Package compatibility should be checked for the installed Kali release.

## Restart NetworkManager

After installing the plugin:

```
sudo systemctl restart NetworkManager
```

This restarts network management and may temporarily interrupt network connectivity.

If possible, perform this operation with local console access or another reliable recovery method.

## Configure an L2TP/IPsec VPN

The GNOME graphical configuration workflow is generally:

1. Open **Settings**.
    
2. Select **Network**.
    
3. Locate the VPN section.
    
4. Select **Add VPN** or the option to add a new connection.
    
5. Select **Layer 2 Tunneling Protocol (L2TP)**.
    
6. Enter the VPN gateway address.
    
7. Configure the username and authentication method.
    
8. Open the IPsec settings.
    
9. Enable IPsec for the connection.
    
10. Configure the required IPsec authentication details.
    
11. Save the connection.
    
12. Connect and verify the result.
    

The exact labels and available options depend on the desktop environment and plugin version.

## Important Configuration Fields

|Field|Description|
|---|---|
|Gateway|Address or hostname of the VPN server.|
|Username|Account used for VPN authentication.|
|Password|User authentication secret, if required.|
|IPsec enabled|Activates IPsec protection for the L2TP tunnel.|
|Pre-shared key|Shared authentication secret used by the IPsec gateway, when configured for PSK authentication.|
|Phase 1 proposal|Cryptographic parameters for IKE negotiation.|
|Phase 2 proposal|Cryptographic parameters for IPsec traffic protection.|
|PPP settings|Authentication and point-to-point network settings.|

Use the exact authentication and cryptographic parameters provided by the VPN administrator.

Do not assume that all VPN gateways use the same settings.

## Command-Line Management

NetworkManager connections can be managed using `nmcli`.

### List Network Connections

```
nmcli connection show
```

Displays configured network connection profiles.

### List Active Connections

```
nmcli connection show --active
```

Displays currently active network connections.

### Show Network Devices

```
nmcli device status
```

Displays network device status.

### Show NetworkManager Status

```
systemctl status NetworkManager
```

Displays the NetworkManager service status.

### Activate a VPN Connection

```
nmcli connection up "VPN_CONNECTION_NAME"
```

Replace the connection name with the actual configured profile name.

### Disconnect a VPN Connection

```
nmcli connection down "VPN_CONNECTION_NAME"
```

Disconnects the selected connection.

### Inspect a VPN Profile

```
nmcli connection show "VPN_CONNECTION_NAME"
```

Displays configuration details. Review the output before sharing it because it may reveal internal network information.

## Useful Troubleshooting Commands

### Check NetworkManager Logs

```
sudo journalctl -u NetworkManager -f
```

Follows NetworkManager logs.

### Check strongSwan Status

```
sudo ipsec statusall
```

Displays detailed IPsec status when using the compatible strongSwan starter interface.

For a `swanctl`-based installation:

```
sudo swanctl --list-sas
```

### Check L2TP Service

```
sudo systemctl status xl2tpd
```

The service may not exist or may be managed differently depending on the plugin and IPsec backend.

### Check Network Interfaces

```
ip address
```

Displays network interfaces and assigned IP addresses.

### Check Routing Table

```
ip route
```

Displays current routes.

### Check DNS Configuration

```
resolvectl status
```

Displays DNS configuration on systems using systemd-resolved.

## Network Ports and Protocols

Common network requirements for L2TP/IPsec include:

|Port or Protocol|Purpose|
|---|---|
|UDP 500|IKE negotiation.|
|UDP 4500|IPsec NAT Traversal.|
|UDP 1701|L2TP communication, normally protected by IPsec in L2TP/IPsec deployments.|
|ESP (IP protocol 50)|IPsec Encapsulating Security Payload when not encapsulated through NAT Traversal.|

Firewall and network policies must match the VPN gateway's configuration.

L2TP should not be exposed without appropriate IPsec protection.

## Understanding the Connection Process

A successful VPN connection generally requires:

- The VPN gateway to be reachable.
    
- IKE negotiation to succeed.
    
- IPsec authentication to succeed.
    
- IPsec security associations to be established.
    
- L2TP tunnel negotiation to complete.
    
- PPP authentication and configuration to succeed.
    
- Appropriate routes and DNS settings to be applied.
    

A connection profile appearing in NetworkManager does not mean that a VPN tunnel is established.

Likewise, an active NetworkManager connection should be verified using IPsec status, interface information, routing, and connectivity tests.

## Common Problems

|Problem|Possible Cause|Recommended Action|
|---|---|---|
|L2TP option missing|Plugin or desktop integration not installed|Verify plugin packages and restart NetworkManager.|
|VPN connection fails immediately|Incorrect gateway or authentication configuration|Verify the gateway and account settings.|
|IPsec negotiation fails|PSK, certificate, or proposal mismatch|Review IPsec authentication and cryptographic settings.|
|IPsec connects but L2TP fails|L2TP or PPP configuration problem|Review L2TP and PPP logs.|
|VPN connects but no internal access|Missing routes or incorrect traffic selectors|Inspect routes and gateway configuration.|
|DNS does not work|DNS settings not applied correctly|Inspect NetworkManager and system DNS configuration.|
|Service commands unavailable|Different backend or service architecture|Identify installed components and their service units.|

## Security Considerations

- Use IPsec protection for L2TP traffic.
    
- Protect VPN usernames and passwords.
    
- Protect pre-shared keys and certificates.
    
- Use strong and compatible cryptographic settings.
    
- Verify the VPN gateway identity.
    
- Avoid publishing VPN profiles containing secrets.
    
- Restrict access to private network resources.
    
- Keep NetworkManager and VPN components updated.
    
- Review VPN routes and DNS settings.
    
- Disconnect unused VPN sessions.
    

## NetworkManager-L2TP vs strongSwan

|Basis|NetworkManager-L2TP|strongSwan|
|---|---|---|
|Main purpose|Integrates L2TP VPN connections with NetworkManager.|Implements IPsec and IKE VPN functionality.|
|User interface|Supports graphical NetworkManager configuration.|Commonly managed through configuration files and command-line tools.|
|Protocol|L2TP combined with IPsec.|IPsec using IKE.|
|Typical use|Desktop remote-access VPN connections.|Site-to-site and remote-access IPsec deployments.|
|Configuration|Managed through NetworkManager profiles.|Managed through supported strongSwan configuration interfaces.|
|Relationship|Uses an IPsec implementation for tunnel protection.|Can provide the IPsec functionality used by an L2TP/IPsec setup.|

NetworkManager-L2TP is not a replacement for strongSwan. In a compatible configuration, the NetworkManager plugin manages the L2TP connection while the IPsec implementation provides its security layer.

## Practical Troubleshooting Workflow

1. Confirm that the VPN plugin is installed.
    
2. Confirm that NetworkManager is running.
    
3. Verify the VPN gateway and authentication settings.
    
4. Check that the IPsec backend is installed and operational.
    
5. Attempt to connect through NetworkManager.
    
6. Review NetworkManager logs.
    
7. Check IPsec security association status.
    
8. Check L2TP and PPP logs if IPsec succeeds but the tunnel does not.
    
9. Verify assigned addresses and routes.
    
10. Test access to an authorized internal resource.
    
11. Document the connection result and remaining issues.
    

## Advantages

- Integrates L2TP VPN into NetworkManager.
    
- Supports graphical VPN configuration.
    
- Provides centralized connection management.
    
- Works with compatible IPsec implementations.
    
- Useful for Linux desktop remote-access setups.
    
- Supports command-line connection management through `nmcli`.
    

## Limitations

- Requires a compatible VPN gateway.
    
- L2TP requires IPsec protection for secure use.
    
- Configuration can involve several separate components.
    
- Troubleshooting may require knowledge of IKE, IPsec, L2TP, and PPP.
    
- Backend compatibility can vary by distribution and release.
    
- Some modern VPN environments may use alternatives such as IKEv2 or WireGuard instead.
    

## Best Practices

- Use only L2TP connections protected by IPsec.
    
- Confirm compatibility with the VPN administrator.
    
- Protect all authentication secrets.
    
- Use supported strong cryptographic settings.
    
- Keep VPN software updated.
    
- Review assigned routes and DNS settings.
    
- Verify the tunnel instead of relying only on the connection status.
    
- Do not expose internal VPN configuration publicly.
    
- Maintain an alternative network recovery method when changing VPN settings.
    

## Practical Work and Evidence

For a NetworkManager-L2TP lab, retain:

- Installed plugin and IPsec package versions.
    
- NetworkManager service status.
    
- Sanitized VPN connection profile.
    
- Connection attempt logs.
    
- IPsec status output.
    
- L2TP and PPP troubleshooting information.
    
- Interface and routing information.
    
- Successful or failed connectivity test results.
    

A configured profile or installed package is not evidence of a successful VPN connection. Record whether IKE negotiation, IPsec security associations, L2TP establishment, and network connectivity were actually verified.

## References

- NetworkManager-L2TP GitHub: [https://github.com/nm-l2tp/NetworkManager-l2tp](https://github.com/nm-l2tp/NetworkManager-l2tp)
    
- NetworkManager documentation: [https://networkmanager.dev/docs/](https://networkmanager.dev/docs/)
    
- NetworkManager command-line reference: [https://networkmanager.dev/docs/api/latest/nmcli.html](https://networkmanager.dev/docs/api/latest/nmcli.html)
    
- strongSwan documentation: [https://docs.strongswan.org/](https://docs.strongswan.org/)
    
- Linux IPsec documentation: [https://man7.org/linux/man-pages/man8/ip-xfrm.8.html](https://man7.org/linux/man-pages/man8/ip-xfrm.8.html)