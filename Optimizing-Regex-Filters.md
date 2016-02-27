# Optimizing Regex Filters

K-Wall's regular-expression ("regex") based filtering system is extremely powerful, but can be touchy to implement without causing a lot of false positives or missing a lot of spam. Here are a few tips to help with detection:

* K-Wall uses the International Components for Unicode (ICU) regex engine, which can handle pretty much anything relating to Unicode text. Refer to [ICU's Regular Expressions reference](http://userguide.icu-project.org/strings/regexp) for specifics on formatting, metacharacter meanings, etc. 
* If the configuration file options `strip_punctuation` and `strip_whitespace` are set to `true`, K-Wall will automatically remove one or both from packets before testing. If either or both of these are in use, there is no need to check for punctuation and/or whitespace between characters (e.g., ". c'o'm" will be autoconverted to "com".)
* Mathematical operators (such as =) and currency symbols (such as $) are NOT considered punctuation, and can be tested for specifically. (Checking for `(\x3d.*\x24)|(\x24.*\x3d)` is a pretty good way to catch RMT spam.)
* Always do a set check for characters with numeral "leetspeak" equivalents, even if using deobfuscation, as trying to separate a "1" from "l" or "i" is often problematic. For example, instead of detecting "gold", try detecting g[o0][l1]d
* For North American players, consider checking for multiple uses of the entire Unicode range above 255. These are almost never used in legitimate chat traffic among English and Spanish speakers but see heavy use by RMT spammers. (By way of example, `([\u0100-\U0010ffff]{3,})` will detect 3 or more uses of >255 value characters.)
* K-Wall has a powerful tool in its Unicode deobfuscator, which can be used to convert game-specific Unicode confusables (characters that look like other characters) to plain equivalents. Use this to stop RMT spammers from using look-alike characters to avoid detection.
* Use weights to "dial in" regex filters based on their likelihood of tripping on legitimate chat traffic - if some filter tends to false-positive on regular traffic, reduce its weight a bit, and if you have a filter that never triggers on anything but RMT spam,increase its weight. Any message that receives 100 or more weight in filter trips is discarded.
* Everything that K-Wall shows on screen is saved to a log file, including packet contents. Make use of these to refine your filters and filter weights.

...

IMPORTANT NOTE ABOUT K-WALL AND REGEX FILTERS

K-Wall performs some preprocessing on incoming packets before performing regex checks. This preprocessing can adversely effect regex functionality if not accounted for.

First, the incoming packet is normalized using Normalization Form KC (NFKC), so regex filters should be aware of possible Unicode conversion/deconstruction. Then, the entire packet is converted to lowercase, so regex filters should be configured with the idea of being case-insensitive. 

Additionally, configuration files can provide a true value for either (or both) the strip_punctuation or strip_whitespace keys and trigger ICU transliteration to remove punctuation and/or whitespace, so if either or both of these are implemented, again, regex filters will need to accommodate.

Finally, K*Wall includes powerful deobfuscation tools, including a configurable multiple-character converter (for doing things like converting "()" to "o") and a powerful Unicode deobfuscator for removing confusables (for doing things like converting "" to "m"). Both of these run before regex checking, and can be used to pre-screen certain types of anti-filter obfuscation on the part of RMT spammers.
