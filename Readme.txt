A firewall filters traffic by examining network packets (data sent over a network) and deciding whether to allow or block them based on predefined security rules.
It works at different layers of the network (e.g., network, transport, or application) and uses criteria such as:

IP addresses (source and destination)

Ports (e.g., 22 for SSH, 80 for HTTP)

Protocols (e.g., TCP, UDP)

Packet contents (deep packet inspection)

There are two main types:

Ingress filtering – controls incoming traffic from external networks.

Egress filtering – controls outgoing traffic from inside the network.

Essentially, a firewall acts as a gatekeeper, enforcing rules that permit trusted communication while blocking suspicious or unauthorized traffic.



Firewall Configuration using UFW and GUFW

1. Using UFW (Command Line)

- Check firewall status
sudo ufw status

- Enable the firewall
sudo ufw enable

- Deny inbound traffic on a specific port (example: Telnet – port 23)
sudo ufw deny 23/tcp

- Allow inbound traffic for SSH (port 22)
sudo ufw allow 22/tcp

- Delete a specific firewall rule
sudo ufw delete deny 23/tcp




2. Using GUFW (Graphical Interface)

1. Install GUFW: Sudo apt install gufw and Open GUFW (search for "Firewall Configuration" in the application menu).
2. Switch the Status toggle to ON.
3. Go to Rules → Add.
4. In the Preconfigured tab:
   - Select Telnet → Policy: Deny → Direction: Incoming → Add.
   - Select SSH → Policy: Allow → Direction: Incoming → Add.
5. Save and close GUFW.
6. reset ufw: sudo ufw reset.
