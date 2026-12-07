# PANTHEON

> **The playground dataset of [Heraldry](https://github.com/archicionado/heraldry).** 

Pantheon is an invented software landscape, openly shared: the systems are fictional and nothing in it comes from a real client or company. It exists to be explored, broken and cloned.

Seven realms, named after Greek myth: Olympus runs the control plane, Erebos swallows logs and traces, Lethe forgets on demand, Moirai spins long-running workflows, Asphodel holds the analytics, Elysium serves the citizens, Tartarus is the underworld spike.

![](./birdview.svg)

 Each realm owns, side by side in its own folder, what a real team would keep:
- a Structurizr workspace (`workspace.dsl`), the C4 model
- its ADRs (`adrs`)
- its tech radar entries (`radar`)
- its branding: icons and the signature colour (`icons`, plus the colour in the DSL styles)

The umbrella `workspace.dsl` links the realms into one landscape, and `_adrs` and `_radar` hold the cross-cutting decisions and radar.