
# Live collaboration in GeometrySketch

*Last updated: 22 December 2026*

Live collaboration lets several people view and edit a document together. One
device starts the session as the **host**. Everyone can see changes, but only
one person can edit at a time. The host decides who can join and who can edit.

## What you need

- GeometrySketch on every device, preferably the same current version.
- A local network where the devices can reach each other.
- The number of participants that can collaborate reliably depends on the
  performance of the devices and the network.
- Local network access or a firewall exception when prompted by your device.

No account or cloud service is required.

Live collaboration is a Pro feature and is also available with a valid school
license. By default, its button is pinned to the top-right of the toolbar; you
can change its position in the toolbar layout editor.

## Start or join a session

1. Open a document and start a collaboration session in GeometrySketch. Choose
   which pages or folders to share.
2. Share the displayed invitation code and address or the QR code with the
   people you want to invite. The code expires after ten minutes.
3. Participants select **Join session**. They can select a discovered session,
   enter the address and code, or scan the QR code (Android and iOS).
4. As a participant, choose where to save the document or which existing
   document to integrate it into.
5. The host approves the request unless automatic approval is enabled. The
   host can then grant editing rights.

Use the collaboration bar to see the status and raise your hand. The host can
take back editing rights or end the session. On a phone or tablet, the host
should keep GeometrySketch open in the foreground.

## If you cannot connect

1. Check that the session is running and that the address, displayed port, and
   invitation code are correct. Try a new code if needed.
2. Check that the devices are on the same network and GeometrySketch has local
   network access and any required firewall permission.
3. If the session is not discovered automatically, use the QR code or enter
   the address and code manually.
4. Guest and school Wi-Fi may prevent devices from connecting to each other
   using **client isolation**. A manual address or QR code cannot bypass this
   restriction. Ask the network administrator to allow connections to the host
   or exempt the host device from client isolation, or use another suitable
   network. Access to the TCP port shown by the host must be allowed.
5. A VPN is only an option if it connects the devices and the host's port is
   reachable. Automatic discovery may not work over a VPN; enter the host's
   VPN address and displayed port manually in that case.

## For network administrators

- **Session connection:** Each participant device initiates a TCP connection
  to the host. The host prefers port **47820**. If it is occupied, the app
  selects another free port; use the port displayed by the host. Return traffic
  on established connections must be allowed. Direct connections between
  participant devices are not required for the session.
- **Client isolation and firewall:** If supported, configure a specific
  exception allowing participant devices to reach the host. The host's
  device may also need to be exempted from client isolation, depending on the
  access point. The host firewall must also allow inbound connections on the
  displayed port. Restrict access to the necessary devices and networks where
  possible: the host listens on all IPv4 interfaces. A firewall rule alone is
  not sufficient if the access point still blocks the connection through
  client isolation.
- **Automatic discovery (optional):** mDNS/Bonjour uses UDP port **5353**
  and service type `_gsketch._tcp`. Multicast must work on the network;
  discovery is not automatically available across subnets. Without discovery,
  participants can use the QR code or manually enter the host address and
  port, provided the TCP connection is allowed.
- **Test the connection:** While the session is running, a Windows client can
  run `Test-NetConnection -ComputerName 192.168.0.10 -Port 47820`, replacing
  the address and port with those displayed by the host. A `True` result for
  `TcpTestSucceeded` confirms TCP reachability only, not automatic discovery or
  a successful session join.

## What is shared?

The host chooses which pages and folders to share. Unshared pages remain
private. Participants receive a local copy of the shared content or integrate
it into an existing document. Only share invitation and QR codes with people
you want to invite.
