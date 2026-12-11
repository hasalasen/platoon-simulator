# Platoon simulator

An interactive toy model of adaptive cruise control: a leader and k followers joined by virtual springs and dampers.

- Unidirectional and bidirectional control laws, with gains α, β (and ᾱ, β̄, α̲, β̲) changeable while the platoon moves
- Leader maneuvers: 40 → 60 mph in 1 s, hard braking, stop-and-go, oscillating speed, steady cruise
- Dashboard: spacing, velocity, acceleration, spacing error, α–β plane with damping ratio and string gain, fuel use per car and over time, safety log and a table of collisions

The whole app is the single file `index.html`. Open it in any browser, or serve it with GitHub Pages.

Numbers are illustrative and meant for teaching, not real vehicle data.
