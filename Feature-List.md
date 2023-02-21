# Artistic Goals
- create something to wind down to after a long day of work
- let viewers experience some aspects of a sense of belonging
- encourage viewers to view with their friends
- [See more on the event page](https://cfa.nus.edu.sg/naf2023/event/be-longing/)

# Technical Goals
- not laggy experience
- runnable on iOS and Android
- reasonable app size

# Feature List
### Art (ian, complete by recess week)
- [ ] (bug) fix sparkler to the camera (make collisions into triggers)
- [x] Implement sparkler, hearth, balloon spawning models and particle effects
- [ ] make sparkler burn out (the spark moves, dimmer lights, smaller size, extinguishes)
- [ ] add sparkler sounds
- [ ] make balloons deflate, fall down, turn on collision and rest on floor, new ones stop growing
- [ ] as viewers increase, balloon emission increases

burning out makes these things happen:
- [ ] start smoke particles
- [ ] (local) all balloons falling down, 
- [ ] (optimisation) when all have died (count == 0), disable balloon particle systems
- [ ] add desaturation filter (excluding fire, depending on hardness to implement)

make these things relight the sparkler:
- [ ] hearth
- [ ] other sparklers
- [ ] Relighting makes the saturation return to normal, balloons start spawning again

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
- [ ] refer to AR Voyager demo app [Google Play](https://play.google.com/store/apps/details?id=com.nianticlabs.ar.voyage&hl=en&gl=US) [App Store](https://apps.apple.com/my/app/ar-voyage/id1576776329) to Design User Flow and all screens
- [ ] Implement Start Menu
- [ ] Implement (skippable) pages of still-image tutorial
- [ ] Implement VPS Localisation Guide
- [ ] Implement Pause Menu (can see the tutorial from here again)
- [ ] (nice to have) Implement screenshot button / mode
- [ ] Implement about page

### Backend
- [ ] Implement VPS Localisation for balloons and hearth to be at their correct locations
- #6
- [ ] Implement networking: allow people to join a shared scene
- [ ] Find a way to detect night time and sun direction. if too hard / expensive, find a good way to cheat this

### Testing
- [ ] (3 Mar) Test Android VPS on site (Ian)
- [ ] (14 Mar) Test iOS VPS on site

21st March opening day, have it fully functioning a week or 2 before