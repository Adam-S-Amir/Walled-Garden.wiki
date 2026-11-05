# Day 0

See [Hardware](Hardware).

# Day 1

I'm starting over, don’t got all my computer equipment with me, so I'm making do with what I have.  

I’m doing this quick and dirty, because I’m such a chad. I don’t have a dedicated PC to host the NAS, **BUT** I do have my HTPC (Beelink SER8 R7, Fedora 43).

I'm such a Chad, I'm not even mounting the drives properly. I’m hosting the NAS straight from the `/run/media/user/` folder. The login to the entire NAS is a root user. Even though the password to the NAS for the root user is different than the root password, it's still a root user. As a matter of fact, all my devices connect to a TP Link extender (**all have SSH enabled**), so anyone on my wifi can see all my traffic. I intend to fix this with an RPi3B+ I have on hand. Additionally, I don’t know when I’ll get my grubby hands on a dedicated PC but I might use an extra RPi3B (different RPi) I have to host the NAS.

My drive setup is pretty chad too. Right now, I'm using a WD Red @ 4TB & a Seagate Portable HDD @ 5TB to host my media. Two different drives, two different USB adapters, no cooling whatsoever (I'm just better). 

**Chad Moves Made Thus Far:** 6

- [x] Get some sort of NAS up & running
- [ ] Create an AP/extender
- [ ] Setup a firewall
- [ ] Run Tests
- [x] Use /run/media/ (temp directory) instead of a proper mounting directory
- [x] Root access to everything
- [x] Drives running hot with no cooling
- [x] Single flat network for everything (no segmentation)
- [x] No firewall between devices

## FUTURE NOTE

  This entire setup is a house of cards. Obviously this isn't what I want as the end goal of this project to look like. When I'd started this I didn't have all the hardware listed in the [Hardware](wiki). Most of the problems here will be solved much more easily later on. However, I want to note that I intentionally setup Day 1 to be so chaotic. I wanted to quickly demonstrate that it's not difficult to do what I'm doing, from an "in-practice" perspective. With modern hardware and a basic understanding of the terminal, anyone can make a NAS. But the overall health/risk profile such a quick setup can be is what matters most.

Risk Rating: 🌶️🌶️🌶️🌶️🌶️+ (∞/5)
- Mount Point: /run/media/user/ → *This is a temp folder. My data (all 6.5TB) isn't mounted safely/at all.*
- Authentication: Root login only → *Why have one user when you can have ALL the users?*
- Network: TP-Link extender → *Privacy is overrated. Let my whole apartment see all my traffic.*
- Cooling: None → *The heat will get to my drives before a bad actor does.*
- SSH Everywhere: Ease of use → *As safe as a submarine with a screen door.*

**Current Network Topology:**

- [ISP]
- |
- [Roommate's Router]
- |
- [Extender] ← Anyone in the apartment can see everything
- ├── [Laptop]
- ├── [Phone]
- ├── [Beelink SER8 - HTPC/NAS]
- │   ├── WD Red 4TB (USB)
- │   └── Seagate 5TB (USB)







