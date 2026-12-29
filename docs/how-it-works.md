# How the map is worked out

Nothing on the map is specific to one installation. Every node, edge, tier and
position is derived from the instance's own data, so the card needs no
maintenance and survives you moving a dongle.

- [Where each part comes from](#where-each-part-comes-from)
- [Problems](#problems)
- [The entity finder](#the-entity-finder)
- [When the map is missing something](#when-the-map-is-missing-something)

## Where each part comes from

- **Hardware** from Supervisor's `/hardware/info`, with ownership edges
  found by matching a device's by-id path, mount point *or filesystem
  label* against each add-on's own options. The edge is labelled with the
  option that matched, e.g. `owns (serial.port)` or `serves (moredisks)`
- **Re-published shares are followed**: where one add-on mounts a disk and
  serves it over SMB (detected from its published ports, not its name), the
  add-ons referencing that disk are drawn downstream of the *share* rather
  than hanging off the hardware, because that is the dependency that breaks when
  that add-on stops
- **Tiers from ports**: 53 is network infrastructure, a VPN port is remote
  access, an add-on publishing hostnames for other things is a way in
- **Service edges** from the add-ons an add-on names in its own options
  (`mqtt://core-mosquitto:1883` becomes an edge labelled `mqtt.server`)
- **Public URLs** from the tunnel add-on that routes them, read from its
  options, or from its log when the tunnel is managed remotely and the
  rules never touch disk
- **Exported shares as nodes**: disk → the add-on exporting it → the share
  → everything mounting it, so the chain is visible rather than implied by
  edge labels
- **The boundary as a node**: a dashed **Internet** node with every way in
  one hop from it, so entry and exit points are obvious at a glance
- **Both addresses on each card**: the LAN address someone would type, and
  the public hostname it answers to in a filled amber pill, so
  you can see what is public without reading the card
- **Each add-on's own icon**, served by Supervisor through a signed URL,
  with the status colour on the card's top stripe
- **One node per integration**, not per config entry: an integration that
  makes an entry per device or per helper is merged, with the count in the
  label and the worst of its states as its colour; the entries themselves
  stay in the list below the map and in the node's detail panel
- **Routers** from integrations reporting `device_tracker` entities with
  `source_type: router`
- **Positions** by a barycentre pass that keeps connected nodes near each
  other, not by hand-written coordinates

## Problems

An add-on can be "started" and an integration "loaded" while every entity they
serve is dead. So entity states, the repairs registry and System Health are
resolved back onto the node that owns them: a node serving unavailable entities
gets a red outline and an `n/total unavailable` count, and open repair issues
land on the node for their domain.

## The entity finder

The entity finder resolves an entity to a node in this order:

1. For a protocol integration such as MQTT, the add-ons that publish that
   protocol's port, because they are what actually serves the entity.
2. The integration's own node, if it was placed in one of the tiers.
3. The entity's config entry in the Integrations grid.

It can't point at an entity with no registry entry, or one from a
YAML-configured platform with no config entry behind it. It says so rather
than guessing.

## When the map is missing something

Turn on **Show the evidence panel** in the visual editor (card ⋮ → Edit →
**Live data & joins** → **Show the evidence panel**). It lists, per add-on,
the ports it publishes, the roles and tier derived from them, its option
keys, whether its log was read and every edge derived for it.

For a public hostname that isn't landing on the add-on serving it, the
**Route discovery** and **External routes** sections walk the whole chain:
which logs were read and what came out of them, which add-ons were skipped
and why, what is being treated as local, and for each rule the host and port
parsed out of it plus exactly why it did or didn't match. When it didn't, every
port each add-on reports is listed too.

If an add-on shows no ports, no matched options and no log evidence, the
information genuinely isn't in any API the card can reach, and no amount of
configuration will surface it.
