# Updating Vyos

## Important Command Syntax
- Command to set firewall rules
`set firewall name [name of firewall] rule [rule number] [rule]`

- Command to create zones
`set zone-policy zone [zone name] interface [interface name]`

# Configuring RIP
- Basic LAN-to-DMZ config 
`set firewall name LAN-to-DMZ rule 10 action accept`

`set firewall name LAN-to-DMZ rule 10 description "Allow HTTP from LAN to web01"`

`set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3`

`set firewall name LAN-to-DMZ rule 10 destination port 80`

`set firewall name LAN-to-DMZ rule 10 protocol tcp`

`commit`

`save`
# Firewall Zones Creation

## Commands for Basic Setup of Firewall Zones
`set firewall name WAN-to-LAN default-action drop`

`set firewall name WAN-to-LAN enable-default-log`

`set zone-policy zone LAN from WAN firewall name WAN-to-LAN`

## Setting Zone-Policy Zones on MGMT01
`set zone-policy zone LAN interface eth0`

`set zone-policy zone MGMT interface eth1`

Can delete zones with

`delete zone-policy zone [zone name] interface [interface name]`
# Debugging Firewall Blocks

## Important tools for debugging Firewall Blocks
1. Check configuration for errors
2. Test pings
3. Testing connection between different boxes to isolate the issue
4. Once issue is isolated, start checking affiliated configs for related errors, etc.

# Exporting Vyos Configurations

`show configuration commands > filename.txt`

Can export further