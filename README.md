# Minecraft Fabric Compatibility Patch

This project provides a minimal compatibility patch for Minecraft 1.21.1 Fabric, targeting conflicts between Meteor Client, Wurst, and Vector Addon.

It removes Meteor Client’s hard incompatibility check against Wurst and fixes a null pointer crash in Vector Addon’s `AntiScreen` handling when joining a server.

The goal is to preserve the original behavior of the mods while making them work together more reliably.
