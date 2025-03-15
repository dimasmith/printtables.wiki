# Requirements

## System purpose

3D-printing orders with multiple parts is challenging. Keeping track of printed parts and built assemblies is
tedious. Printtables helps to simplify tracking of printed parts.

The inventory management systems are often too complex for small 3D-printing shops. Printtables is a simple
solution for small shops.

One unique manufacturing quirk in 3D printing is print table composition. Placing multiple identical parts on
a single table often speeds up printing. Printtables is aware of this fact and helps to manage print tables.

## High-level functional requirements

- Manage blueprints. A blueprint is a 3D-printed part or assembly that can be manufactured and places into
  stock.
- Manage stock. A stock is a store of manufactured parts and assemblies.
- Manage orders. An order is a request to manufacture a part or assembly. Orders are fulfilled via taking
  parts from stock.

## High-level quality attributes

It should be possible to access Printtables from most of devices. A typical scenario is adding parts to stock
right after removing them from the printer and doing the initial check. It's easier to do this on a mobile
device.

Deployability. It should be easy to run Printtables in home or a small shop. It should be possible to run it
on a small machine. Required infrastructure should be minimal.

Upgradeability. It should be easy to upgrade Printtables to a newer version. The data migration should be
automatic.

## Concerns and open questions

- How to handle the case when a part is not good enough to be placed into stock?

- How many users should be supported?

## Constraints
