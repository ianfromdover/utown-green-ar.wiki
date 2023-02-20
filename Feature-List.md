# Artistic Goals
- create something to wind down to after a long day of work
- let viewers experience some aspects of a sense of belonging
- encourage viewers to view with their friends

# Technical Goals
- not laggy experience
- runnable on iOS and Android
- reasonable app size

# Feature List
### Art (ian)
bugs:
- [ ] fix sparkler to the camera (make collisions into triggers)
features:
- [x] Implement sparkler, hearth, balloon spawning models and particle effects
- [ ] make sparkler burn out (the spark moves, extinguishes)
- [ ] add sparkler sounds
- [ ] make balloons deflate, fall down, collide and rest on floor, new ones stop growing
burning out triggers these:
- [ ] start smoke particles
- [ ] (local) all balloons falling down
- [ ] add desaturation filter (excluding fire, depending on hardness to implement)
make these things relight the sparkler:
- [ ] hearth
- [ ] other sparklers

### UI
- [ ] Design User Flow and all screens
- [ ] Implement Start Menu
- [ ] Implement (skippable) pages of still-image tutorial
- [ ] Implement VPS Localisation Guide
- [ ] Implement Pause Menu

### Backend
- [ ] Implement VPS Localisation for balloons and hearth to be at their correct locations
- [ ] Implement networking: allow people to join a shared scene

### Testing
- [ ] (3 Mar) Test Android VPS on site (Ian)
- [ ] Test iOS VPS on site