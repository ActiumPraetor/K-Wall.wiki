### K*Wall :: Open-Source Anti-RMT-Spam Firewall
# Welcome!

Welcome to the K*Wall git wiki. Please choose a path:

Downloading K*Wall
Using K*Wall
Creating Configuration Files
Optimizing Regex Filters
FAQ
License
Credits & Thank-Yous


You may be asking, "what is K*Wall?"

K*Wall is a purpose-specific packet-inspection firewall designed to basically do one thing: filter the chat in online games. To be more specific, K*Wall is intended to filter out RMT spam (among other things) from text chats in MMOs.

K*Wall is coded to be relatively codepage-agnostic - it doesn't care what form the chat text takes as long as it translates into some flavor of Unicode, ASCII, or ANSI - and as such should work with practically any game in any language that sends chat text in unencrypted/clear-text form.

K*Wall acts as an application firewall, which means that it intercepts traffic flowing into the game through an Internet connection, and selectively passes or drops the individual packets depending on what they contain.


