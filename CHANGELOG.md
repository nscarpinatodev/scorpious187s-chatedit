# Changelog

## 1.3.0

- Foundry 14 is now required. Worlds on Foundry 13 should use version 1.2.1, which has the fix below: the link to install it is in [this module's Readme on GitHub](https://github.com/nscarpinatodev/scorpious187s-chatedit#foundry-compatibility).
- Includes the fix from 1.2.1 for the error `"scorpious187s-chatedit.markdown" is not a registered game setting`, shown while a world loaded with Polyglot active.

## 1.2.1

- Fixed the error `"scorpious187s-chatedit.markdown" is not a registered game setting`, shown while a world loaded with Polyglot active.
- The chat message right-click entries use Foundry 14's current menu format, so they no longer log deprecation warnings. Foundry 13 still works.

## 1.2.0

- Now requires Scorpious187's Module Library, installed automatically as a dependency. The library hosts the family update notifier, so ChatEdit can tell you about its own releases. No changes to chat editing or the typing indicator.
