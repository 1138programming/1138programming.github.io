---
layout: default
title:  Scouting App Computer Overview
author: Joshua Duross
permalink: /scouting app computer/overview.html
nav_order: 1
---

!!w This guide assumes you have at least some experience using c++ or other similar languages. If this is not the case, [w3schools](https://www.w3schools.com/cpp/default.asp) has a fairly straightforward guide on learning the basics.

# Introduction

Before we dive into the specifics of how the scouting app functions, it's important to understand why we're creating it in the first place. In previous years, we've used programs like Google Forms in order to obtain simple data about other teams during competitions, but those programs don't give us the information we want, hence why we're writing our own app. We want *timestamped* data, giving us more information about how to play to our alliance's strengths, and how to play against the opposing alliance's weaknesses.

# Code Design

When coding the program for the scouting app's main computer, things were decided to be programmed fairly low-level, so that we would ultimately deeply understand the things that we coded. This may not have been the best decision in the long run, but during the design process, we tried to take into account the fact that this program may need to be modified, and programmed it accordingly. The code, especially the more complex topics, should also be commented in order to assist with that.

Before you go onto the rest of the articles, some things should be made clear:
- Ideally, this program *shouldn't* need to be modified that much. The job of this program is to get the data from the scouting tablets into a database, and shouldn't really do anything apart from that.
- These articles are **NOT** all an essential read. These are designed to be extensive, and thus you should only need to read up on the sections that you're actually going to be modifying. If you're interested in learning about how everything works, you can read ahead, but know that that is not essential.