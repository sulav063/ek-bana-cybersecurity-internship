# strongSwan – IPsec VPN

## Overview

**strongSwan** is an open-source IPsec-based VPN implementation for Linux and other supported platforms.

It provides encrypted network communication using the Internet Protocol Security (IPsec) framework. It commonly uses IKE (Internet Key Exchange) to establish and manage secure VPN connections.

strongSwan is used to create site-to-site VPNs, remote-access VPNs, and secure connections between networks or individual devices.

## Purpose and Use Cases

strongSwan is used to:

- Establish encrypted VPN connections.
    
- Connect remote offices securely.
    
- Provide remote access to private networks.
    
- Protect communication across untrusted networks.
    
- Authenticate VPN peers.
    
- Establish secure tunnels between Linux systems and compatible VPN gateways.
    
- Support certificate-based and pre-shared-key authentication.
    

## Understanding IPsec

**IPsec** is a suite of protocols used to protect IP network traffic.

It provides security features such as:

- Confidentiality through encryption.
    
- Integrity protection.
    
- Peer authentication.
    
- Protection against replay attacks.
    
- Secure communication between network endpoints.
    

IPsec operates at the network layer, allowing applications to use the secure connection without necessarily needing to implement their own encryption.

## Important IPsec Components

### 1. IKE

Internet Key Exchange (IKE) establishes and manages security associations between VPN peers.

strongSwan supports IKEv1 and IKEv2, although IKEv2 is generally preferred for modern deployments.

### 2. Security Associations

A Security Association (SA) defines the security parameters used to protect communication.

These parameters can include:

- Encryption algorithms.
    
- Integrity algorithms.
    
- Authentication method.
    
- Key material.
    
- Lifetime and rekeying settings.
    

### 3. ESP

Encapsulating Security Payload (ESP) protects IP traffic by providing encryption and, depending on the configuration, integrity and authentication.

### 4. Authentication

VPN peers must authenticate each other.

Common methods include:

- Pre-shared keys.
    
- X.509 certificates.
    
- Public-key authentication.
    
- EAP-based authentication in supported remote-access configurations.
    

### 5. VPN Modes

|Mode|Description|
|---|---|
|Tunnel mode|Protects complete IP packets and is commonly used for site-to-site VPNs.|
|Transport mode|Protects the payload of IP packets while retaining the original IP header.|

## How strongSwan Works

1. A VPN peer initiates an IKE negotiation.
    
2. The peers agree on supported cryptographic algorithms.
    
3. They authenticate each other.
    
4. Key material and security associations are established.
    
5. IPsec traffic protection is activated.
    
6. Data matching the configured traffic selectors is encrypted and transmitted.
    
7. The connection is monitored and rekeyed according to its configuration.
    

## Installation

### Ubuntu and Debian

```
# Update package information
sudo apt update

# Install strongSwan
sudo apt install strongswan

# Check service status
sudo systemctl status strongswan-starter
```

Some distributions and installations use different service units or the newer `charon-systemd` architecture. Check the installed package and service name.

### Kali Linux

```
sudo apt update
sudo apt install strongswan
```

Check the installed version:

```
ipsec version
```

## Important Configuration Files

The configuration depends on the strongSwan architecture and installed version.

Common files include:

|File|Purpose|
|---|---|
|`/etc/ipsec.conf`|Legacy starter-based connection configuration.|
|`/etc/ipsec.secrets`|Authentication secrets for legacy configurations.|
|`/etc/strongswan.conf`|Main strongSwan configuration.|
|`/etc/swanctl/swanctl.conf`|Configuration used by the `swanctl` interface.|
|`/etc/swanctl/conf.d/`|Additional `swanctl` configuration files, where configured.|

Protect files containing authentication secrets. They should not be committed to GitHub or shared publicly.

## Example: Site-to-Site IPsec Configuration

The following is an illustrative legacy `ipsec.conf` configuration for two VPN gateways.

```
config setup
    uniqueids=yes

conn site-to-site
    auto=add
    keyexchange=ikev2
    type=tunnel

    left=192.0.2.1
    leftsubnet=10.10.1.0/24

    right=198.51.100.1
    rightsubnet=10.20.1.0/24

    authby=psk
    ike=aes256-sha256-modp2048
    esp=aes256-sha256
```

The addresses and networks are documentation examples, not real VPN endpoints.

### Configuration Explanation

|Setting|Description|
|---|---|
|`conn`|Defines a VPN connection.|
|`auto=add`|Loads the connection without automatically initiating it.|
|`keyexchange=ikev2`|Selects IKEv2.|
|`type=tunnel`|Uses tunnel mode.|
|`left`|Defines the local VPN endpoint.|
|`leftsubnet`|Defines the local protected network.|
|`right`|Defines the remote VPN endpoint.|
|`rightsubnet`|Defines the remote protected network.|
|`authby=psk`|Uses pre-shared-key authentication.|
|`ike`|Defines IKE cryptographic proposals.|
|`esp`|Defines ESP cryptographic proposals.|

The connection must be configured consistently at both endpoints. Production configurations should use current secure algorithms and parameters supported by both peers.

## Configure a Pre-Shared Key

A legacy configuration may use:

```
: PSK "REPLACE_WITH_A_STRONG_SECRET"
```

Store this in the appropriate secrets file, commonly `/etc/ipsec.secrets` for starter-based configurations.

Protect it:

```
sudo chmod 600 /etc/ipsec.secrets
sudo chown root:root /etc/ipsec.secrets
```

Never use the example text as a real secret. Use a unique, strong secret and distribute it through a secure channel.

## Useful Commands

### Check Version

```
ipsec version
```

Displays the installed strongSwan version.

### Check Connection Status

```
sudo ipsec status
```

Displays connection status.

### Detailed Status

```
sudo ipsec statusall
```

Displays detailed information about connections and security associations when using the compatible starter interface.

### Load Configuration

```
sudo ipsec rereadall
```

Reloads relevant configuration and credentials in supported starter-based deployments.

### Initiate a Connection

```
sudo ipsec up site-to-site
```

Attempts to establish the connection named `site-to-site`.

### Terminate a Connection

```
sudo ipsec down site-to-site
```

Terminates the named connection.

### View Service Logs

```
sudo journalctl -u strongswan-starter -f
```

The service name may differ depending on the installation.

### View IPsec Network State

```
ip xfrm state
ip xfrm policy
```

Displays kernel IPsec security associations and policies.

## The swanctl Interface

Modern strongSwan installations may use `swanctl` instead of the legacy `ipsec.conf` starter interface.

Useful commands include:

```
# List loaded connections
sudo swanctl --list-conns

# List active security associations
sudo swanctl --list-sas

# Load configuration
sudo swanctl --load-all

# Initiate a connection
sudo swanctl --initiate --child CHILD_NAME

# Terminate a connection
sudo swanctl --terminate --ike IKE_NAME
```

The names must match the configured IKE and CHILD_SA definitions.

Do not mix legacy starter commands and `swanctl` workflows without understanding which strongSwan architecture is active.

## Troubleshooting

|Problem|Possible Cause|Recommended Action|
|---|---|---|
|Authentication failed|Incorrect PSK or certificate|Verify credentials and peer identity.|
|No connection established|Network or peer reachability issue|Check routing and firewall rules.|
|Proposal mismatch|Peers do not share cryptographic settings|Review IKE and ESP proposals.|
|No traffic through tunnel|Incorrect traffic selectors or routes|Review protected subnets and routing.|
|Service not found|Different strongSwan service architecture|Inspect installed packages and service units.|
|Connection appears inactive|Configuration not loaded or negotiation failed|Review logs and connection status.|

IPsec commonly uses:

- UDP 500 for IKE.
    
- UDP 4500 for NAT Traversal.
    
- IP protocol 50 for ESP when ESP is not encapsulated in UDP.
    

Firewall and network policies must allow the traffic required by the chosen deployment.

## Security Considerations

- Prefer IKEv2 for modern deployments.
    
- Use strong cryptographic proposals.
    
- Protect private keys and pre-shared secrets.
    
- Verify peer identities.
    
- Use certificates where appropriate.
    
- Restrict VPN traffic to required networks.
    
- Keep strongSwan updated.
    
- Monitor connection and authentication logs.
    
- Review rekeying and SA lifetime settings.
    
- Avoid weak or deprecated algorithms.
    

## Advantages

- Open-source IPsec implementation.
    
- Supports IKEv1 and IKEv2.
    
- Supports certificate and pre-shared-key authentication.
    
- Supports site-to-site and remote-access VPN designs.
    
- Integrates with Linux networking.
    
- Supports modern cryptographic configurations.
    

## Limitations

- Configuration can be complex.
    
- Both peers must have compatible settings.
    
- Routing and firewall rules require careful configuration.
    
- Troubleshooting requires familiarity with IPsec and IKE.
    
- Different strongSwan interfaces use different configuration methods.
    
- Misconfigured traffic selectors can prevent expected traffic from entering the tunnel.
    

## Practical Security Operations Workflow

1. Identify the VPN use case and network requirements.
    
2. Confirm that both endpoints support compatible IPsec configurations.
    
3. Install strongSwan.
    
4. Configure the VPN peers and protected networks.
    
5. Configure authentication securely.
    
6. Verify firewall and routing requirements.
    
7. Load the configuration.
    
8. Initiate the VPN connection.
    
9. Check IKE and IPsec security associations.
    
10. Test communication across the tunnel.
    
11. Review logs and document the result.
    

## Practical Work and Evidence

Retain evidence such as:

- strongSwan version.
    
- Installed service and active status.
    
- Sanitized VPN configuration.
    
- Connection status output.
    
- IKE and ESP security association information.
    
- Relevant service logs.
    
- Routing and connectivity validation.
    

Never publish private keys, PSKs, certificates containing private material, internal VPN addresses, or authentication tokens.

## References

- strongSwan official website: [https://www.strongswan.org/](https://www.strongswan.org/)
    
- strongSwan documentation: [https://docs.strongswan.org/](https://docs.strongswan.org/)
    
- strongSwan GitHub: [https://github.com/strongswan/strongswan](https://github.com/strongswan/strongswan)
    
- IPsec manual: [https://docs.strongswan.org/docs/latest/](https://docs.strongswan.org/docs/latest/)
    
- Linux XFRM documentation: [https://man7.org/linux/man-pages/man8/ip-xfrm.8.html](https://man7.org/linux/man-pages/man8/ip-xfrm.8.html)