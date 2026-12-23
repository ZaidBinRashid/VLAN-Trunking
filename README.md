# VLAN Trunking and Router-on-a-Stick Lab

Two switches (SW1, SW2) and one router (R1). PCs are placed in VLANs 10, 20 and 30. SW1 and SW2 are joined by a **trunk**, and R1 provides **inter-VLAN routing** through a single link ("router on a stick"). Goal: every PC can ping every other PC.

<img width="1630" height="743" alt="Screenshot 2026-12-23 223247" src="https://github.com/user-attachments/assets/a37c35bf-9aef-4d97-9196-dad30134be1a" />

| VLAN | Subnet         | PCs         | R1 Subinterface | Gateway (last usable) |
|------|----------------|-------------|-----------------|-----------------------|
| 10   | 10.0.0.0/26    | PC1, PC2, PC6, PC7 | G0/0.10  | 10.0.0.62             |
| 20   | 10.0.0.64/26   | PC5         | G0/0.20         | 10.0.0.126            |
| 30   | 10.0.0.128/26  | PC3, PC4    | G0/0.30         | 10.0.0.190            |

## Tasks

1. Set the switch ports connected to PCs as **access ports** in the correct VLAN.
2. Make the SW1-SW2 link a **trunk** that allows only the needed VLANs (10, 20, 30), with an **unused VLAN** (e.g. 99) as the native VLAN. Make sure all VLANs exist on both switches.
3. Connect SW2 to R1 as a **router on a stick**, using subinterfaces with the last usable address of each subnet.
4. Test by pinging between PCs.

## Key Concepts

**Access port**: carries traffic for one VLAN only. Used for end devices (PCs).

**Trunk port**: carries traffic for multiple VLANs over one link using **802.1Q tagging**. Each frame is tagged with its VLAN ID.

**Native VLAN**: the one VLAN whose frames are sent **untagged** on a trunk. Using an unused VLAN as native is more secure, and it must match on both ends.

**Router on a stick**: devices in different VLANs cannot talk without a Layer 3 device. One physical router interface is split into **subinterfaces**, one per VLAN, and each acts as that VLAN's default gateway.

## Syntax

**Create a VLAN (both switches)**
```
vlan <vlan-id>
```

**Access port**
```
interface <interface>
 switchport mode access
 switchport access vlan <vlan-id>
```

**Trunk port**
```
interface <interface>
 switchport trunk encapsulation dot1q    ! only on switches that support ISL
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport trunk native vlan 99
```

**Router subinterface**
```
interface <interface>
 no shutdown
interface <interface>.<vlan-id>
 encapsulation dot1q <vlan-id>
 ip address <ip> <subnet-mask>
```

## Example

Trunk on SW1 and the VLAN 10 subinterface on R1:

```
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30
SW1(config-if)# switchport trunk native vlan 99

R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 10.0.0.62 255.255.255.192
```

Each PC then uses its VLAN's subinterface IP as the default gateway.

## Verify

```
show vlan brief
show interfaces trunk
show ip interface brief
ping <ip-address>
```

## Pros and Cons

| Pros                                          | Cons                                              |
|-----------------------------------------------|---------------------------------------------------|
| Only one router interface needed              | Single link is a bottleneck and single point of failure |
| Trunking carries many VLANs over one cable    | Router handles all inter-VLAN traffic (slower than a Layer 3 switch) |
| Cheap and simple for small networks           | Native VLAN mismatch or wrong allowed list breaks connectivity |
| Easy to add a VLAN by adding a subinterface   | Does not scale well to large networks             |
