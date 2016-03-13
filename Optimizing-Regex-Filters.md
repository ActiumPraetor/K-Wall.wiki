# Optimizing Regex Filters

K-Wall's regular-expression ("regex") based filtering system is extremely powerful, but can be touchy to implement without causing a lot of false positives or missing a lot of spam. Here are a few tips to help with detection:

* K-Wall uses the International Components for Unicode (ICU) regex engine, which can handle pretty much anything relating to Unicode text. Refer to [ICU's Regular Expressions reference](http://userguide.icu-project.org/strings/regexp) for specifics on formatting, metacharacter meanings, etc. 
* K-Wall's packet dump contains the end result of all preprocessing up to just before filter checks are performed. The dump is **NOT** the actual packet payload prior to preprocessing, as will be handed off to the game client if the packet isn't rejected. If the configuration file has "unknown" as its "encoding" setting, the dump can contain a mixture of UTF conversions stacked together as K-Wall will attempt to blindly convert each packet into UTF-8, UTF-16LE, UTF16-BE, and UTF-32 in order to catch text if not explicitly told which encoding to use. Always build your regex filters based on the portion of each dump that is readable in the game's/region's default language.
* K-Wall will remove any characters in the `strip_punctuation` and `strip_whitespace` settings. There is generally no need to check for punctuation and/or whitespace between characters (e.g., ". c'o'm" will be autoconverted to "com") unless specific punctuation characters are not being stripped. The packet dumps show what characters have been left behind - anything there can be tested for.
* Some mathematical operators (such as =) and currency symbols (such as $) are NOT considered punctuation, and can be tested for specifically. (Checking for `(\x3d.*\x24)|(\x24.*\x3d)` is a pretty good way to catch RMT spam.)
* Always do a set check for characters with numeral "leetspeak" equivalents, even if using deobfuscation, as trying to separate a "1" from "l" or "i" is often problematic. For example, instead of detecting "gold", try detecting g[o0][l1]d.
* For North American players, consider checking for multiple uses of part of the Unicode range, from 0x0100 up to about 0x0FFF. These are almost never used in legitimate chat traffic among English and Spanish speakers but see heavy use by RMT spammers. (By way of example, `([\u0100-\U00000fff]{3,})` will detect 3 or more uses of 256-1023 value characters.) Note that K-Wall's approach to obtaining Unicode text regardless of specific form will result in loads of false positives if checking for characters in the 0x3000-0x8000 range with "encoding" set to "unknown", so relying on testing for these as a heavy indicator of RMT spam is not advised. (The template weighs this at 25 for this reason.)
* K-Wall has a powerful tool in its Unicode deobfuscator, which can be used to convert game-specific Unicode confusables (characters that look like other characters) to plain equivalents. Use this to stop RMT spammers from using look-alike characters to avoid detection, especially in games that don't render certain Unicode glyphs correctly.
* Use weights to "dial in" regex filters based on their likelihood of tripping on legitimate chat traffic - if some filter tends to false-positive on regular traffic, reduce its weight a bit, and if you have a filter that never triggers on anything but RMT spam, increase its weight. Any message that receives 100 or more total weight in filter trips is discarded.
* Everything that K-Wall shows on screen is saved to a log file, including packet dumps. Make use of these to refine your filters and filter weights.

&nbsp;

IMPORTANT NOTE ABOUT K-WALL AND REGEX FILTERS

K-Wall performs some preprocessing on incoming packets before performing regex checks. This preprocessing can adversely effect regex functionality if not accounted for.

First, the incoming packet is normalized using Normalization Form KC (NFKC), so regex filters should be aware of possible Unicode conversion/deconstruction. Then, the entire packet is converted to lowercase, so regex filters should be configured with the idea of being case-insensitive. 

Additionally, configuration files can provide character values for the strip_punctuation and strip_whitespace keys and trigger the removal of specific punctuation and/or whitespace characters, so again, regex filters will need to accommodate. Generally speaking, it's a good idea to NOT strip out currency symbols and the equals sign via strip_punctuation (and the default template configuration file won't do so), and then use a regex filter to check for these, as regular chat usually doesn't include an equals sign and a dollar sign but RMT spam often does.

Finally, K*Wall includes powerful deobfuscation tools, including a configurable multiple-character converter (for doing things like converting "()" to "o") and a powerful Unicode deobfuscator for removing confusables (for doing things like converting "&#x0271;" to "m"). Both of these run before regex checking, and can be used to pre-screen certain types of anti-filter obfuscation on the part of RMT spammers.

