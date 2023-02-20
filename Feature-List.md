# Artistic Goals
- create something to wind down to after a long day of work
- let viewers experience some aspects of a sense of belonging
- encourage viewers to view with their friends

# Technical Goals
- not laggy experience
- runnable on iOS and Android
- reasonable app size

# Feature List
### Art (ian, complete by recess week)
- [ ] (bug) fix sparkler to the camera (make collisions into triggers)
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

things that need to be synced globally:
- [ ] `Transform` of each viewer's sparkler
- [ ] smoke from each dead sparkler
- [ ] (nice to have) temporary trails from each sparkler relighted by a friend

nice to have:
- [ ] (detail) rotate directional light to match the actual position of the sun
- [ ] (detail) enable 2-3s of temporary trails when touching another sparkler (allowing viewers to draw in the air)
- [ ] (optimisation) make night time trigger the balloons having light
- [ ] (optimisation) simplify viewer particle rendering after a certain distance

### UI
- [ ] Design User Flow and all screens
- [ ] Implement Start Menu
- [ ] Implement (skippable) pages of still-image tutorial
- [ ] Implement VPS Localisation Guide
- [ ] Implement Pause Menu

### Backend
- [ ] Implement VPS Localisation for balloons and hearth to be at their correct locations
- [ ] Implement networking: allow people to join a shared scene
- [ ] Find a way to detect night time and sun direction

### Testing
- [ ] (3 Mar) Test Android VPS on site (Ian)
- [ ] Test iOS VPS on site