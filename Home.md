### K-Wall :: Open-Source Anti-RMT-Spam Firewall
# Welcome!

Welcome to the K-Wall git wiki. Please choose a path:

K-Wall System Requirements & Operating Principles  
Downloading & Compiling K-Wall (or, "hard mode")  
Downloading Precompiled K-Wall Binaries (or, "easy mode")  
Supported And Not-Supported Games  
Creating Configuration Files  
Configuration File Reference  
Optimizing Regex Filters  
FAQ  
License  
Credits & Thank-Yous  
Support The K-Wall Project

### Introduction

You may be asking, "what is K-Wall?"

K-Wall is a purpose-specific packet filtering system designed to basically do one thing: filter the chat in online games. To be more specific, K-Wall is intended to filter out RMT spam (among other things) from text chats in MMOs. K-Wall acts as an application firewall, which means that it intercepts traffic flowing into the game through an Internet connection, and selectively passes or drops the individual packets depending on what they contain.

Basically, if you're familiar with the spam filter in the Guildworks client for Final Fantasy XIV, K-Wall is the global all-games-everywhere equivalent.

K-Wall is coded to be relatively language-/encoding-/codepage-agnostic - it doesn't care what form the chat text takes as long as it translates into some flavor of Unicode, ASCII, or ANSI - and as such should work with practically any game in any language that sends chat text in unencrypted/clear-text form. Once you have a configuration file for the game in question, all you should need to do is launch K-Wall and note that suddenly the chat spam stops cold.

K-Wall uses regular expression (or "regex") matching for maximum flexibility, and permits individual regex filter entries to be weighted for greater detection granularity and to reduce false positives. In fact, the "K" comes from Stephen C. Kleene, the inventor of regular expressions.
