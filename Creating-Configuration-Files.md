# Creating Configuration Files

K-Wall uses a simplified version of the Windows INI file format for configuration information. [Section] headings are not used. Whitespace between the key and the value is not permitted, so "key=value" is good but "key = value" is not. Config files should be saved with standard Windows CRLF end-of-line conventions, and the config file loader/parser is widestring/Unicode aware.

NOTE: This file must be saved as UTF-16LE in order to load properly into K*Wall. If using Notepad, change the "Encoding" setting to "Unicode" (but NOT to "Unicode big endian"). Or, use a text editor that can be configured appropriately.

To use a configuration file, pass its filename as a command-line parameter to K-Wall. If you do not provide a path, K-Wall will assume the file is in the same directory as K-Wall's executable.

. . .

Consider this template, which is a usable configuration file for the NCSoft game "Blade and Soul":

    ;
    ; K*WALL CONFIGURATION FILE TEMPLATE
    ;
    ; K*Wall config files are pretty simple, just an INI-esque key=value format, using regular end-of-line
    ; markers as delineators. Nothing fancy.
    ;
    ; NOTE: This file must be saved as UTF-16LE in order to load properly into K*Wall. If using Notepad, 
    ; change the "Encoding" setting to "Unicode" (but NOT to "Unicode big endian").
    ;
    ;
    ; Lead off with credits where credits are due...
    ;
    description=K*Wall Configuration Template, targeting Blade and Soul
    author=ActiumPraetor



    ;
    ; K*Wall is a multithreaded application. If the traffic on the IP address(s) is pretty slow, use 1-2 
    ; threads. If the IP(s) being monitored have a LOT of traffic you might need to adjust this upward to
    ; minimize latency in-game. The maximum thread count allowed is 64.
    ;
    threads=4
    
    
    
    ;
    ; If the actual chat text follows some sort of command header that is consistent in length (such as
    ; a say/shout/guild/party designator), K*Wall can be instructed to ingore the starting X bytes of 
    ; packet payload.
    ;
    ignore_start=27



    ;
    ; Remove punctuation and/or whitespace prior to regex checking if the value is "true"
    ;
    strip_punctuation=true
    strip_whitespace=true



    ;
    ; K*Wall supports multiple IP/port/protocol combinations (to an extent). You can define up to 8 sets of
    ; protocol, source IP address, and source port. ALWAYS use the same naming convention, e.g., protocol3,
    ; ip3, and port3 as the third set, no leading zeroes, start with 1. Port HAS to be specified but can be 
    ; zero, which means we'll check packets on any port from the given IP.
    ;
    protocol1=tcp
    ip1=64.25.37.254
    port1=0
    protocol2=tcp
    ip2=64.25.37.253
    port2=0



    ;
    ; You can define up to 16 sets of regex and weight. If the regex matches a packet's payload, the weight
    ; is applied. If the total weight exceeds 100 after all regex checks are performed, the packet is dropped. 
    ; So, things that are ALWAYS spam can be given a weight of 100+ to flag the packet on that one match alone,
    ; and things that are less likely to be exclusively RMT spam can be given lower weights. This allows for 
    ; finer granularity in span detection.
    ;
    ; IMPORTANT! If checking for an equals sign ("="), use the hex code `\x3d` instead. The config file parser 
    ; doesn't like finding more than one "=" in a line.
    ;
    ; As was the case for protocol/ip/port, note the naming convention here: regex2/weight2, etc.
    ;
    ; See the K*Wall documentation for details on the regex system being used.
    ;
    regex1=([0-9o].?g.?=)|(=.?[0-9o].?g) 
    weight1=50
    regex2=([0-9o].?u.?+s*.?+d)
    weight2=50
    regex3=(font).*(font)
    weight3=100
    regex4=([\u00C0-\U0010ffff]{3,})
    weight4=25
    regex5=([i1]t[e3]m)
    weight5=50
    regex6=(g[o0][l1]d)
    weight6=25
    regex7=(c[o0]m?)
    weight7=25



    ;
    ; Multiple-character deobfuscation allows K*Wall to convert commonly-seen multi-character squences that are
    ; used by RMT to look like other characters but still evade filters. A classic example of this is to represent
    ; ".com" in an URL as . ( () |\/| Whatever sequence is in "deob_fromX" gets replaced with "deob_toX".
    ; 
    ; Note that these will be processed in order, so order matters. For example, convert "()" to "o" BEFORE
    ; converting "(" to "c", or you'll have to convert "c)" to "o" later, which would seem nonsensical. 
    ;
    ; This is a dynamic array, without a preset limit on the number of entries, but the more you have the longer
    ; it'll take to process a packet, so try to keep it reasonable (say, below 50 entries).
    ;
    ; K*Wall will perform these conversions prior to stripping whitespace/punctuation (if enabled).
    ;
    deob_from1=(dot)
    deob_to1=.
    deob_from2=|)
    deob_to2=d
    deob_from3=[)
    deob_to3=d
    deob_from4=|-|
    deob_to4=h
    deob_from5=|
    deob_to5=i
    deob_from6=[]
    deob_to6=i
    deob_from7=][
    deob_to7=i
    deob_from8=|<
    deob_to8=k
    deob_from9=|_
    deob_to9=l
    deob_from10=|\/|
    deob_to10=m
    deob_from11=/\/\
    deob_to11=m
    deob_from12=|\|\
    deob_to12=m
    deob_from13=|\|
    deob_to13=n
    deob_from14=()
    deob_to14=o
    deob_from15=\/\/
    deob_to15=w
    deob_from16=\/
    deob_to16=v
    deob_from17=&lt;
    deob_to17=<
    deob_from18=&gt;
    deob_to18=>
    deob_from19=(
    deob_to19=c



    ;
    ; Unicode deobfuscation allows K*Wall to convert Unicode characters being used to obfuscate spam so it 
    ; dodges detection, yet still looks enough like the intended advertisement to be effective. A simple
    ; example is using ".CØ𝔪" for ".com" This can also be tweaked to deal with games that don't render 
    ; Unicode characters in a way that's consistent with the standard.
    ; 
    ; Any one symbol provided in "utf_from" will be replaced with the (usually single) symbol in
    ; the matching "utf_to".
    ;
    ; This is a dynamic array, without a preset limit on the number of entries, but the more you have the longer
    ; it'll take to process a packet, so try to keep it reasonable (say, below 50 entries).
    ;
    ; K*Wall will perform these conversions prior to stripping whitespace/punctuation (if enabled).
    ;
    utf_from1=òóôõöø
    utf_to1=o
    utf_from2=ùúûü
    utf_to2=u

K-Wall does attempt to sanity-check the config file to an extent during load, but expect to have to stop and restart K-Wall a lot while tweaking regex filters.

. . .

IMPORTANT NOTE ABOUT K-WALL AND REGEX FILTERS

K-Wall performs some preprocessing on incoming packets before performing regex checks. This preprocessing can adversely effect regex functionality if not accounted for.

First, the incoming packet is normalized using Normalization Form KC (NFKC), so regex filters should be aware of possible Unicode conversion/deconstruction. Then, the entire packet is converted to lowercase, so regex filters should be configured with the idea of being case-insensitive. 

Additionally, configuration files can provide a true value for either (or both) the strip_punctuation or strip_whitespace keys and trigger ICU transliteration to remove punctuation and/or whitespace, so if either or both of these are implemented, again, regex filters will need to accommodate.

Finally, K*Wall includes powerful deobfuscation tools, including a configurable multiple-character converter (for doing things like converting "()" to "o") and a powerful Unicode deobfuscator for removing confusables (for doing things like converting "" to "m"). Both of these run before regex checking, and can be used to pre-screen certain types of anti-filter obfuscation on the part of RMT spammers.
 
. . .

The following configuration key/value pairs are understood by K-Wall:

`description` - A short (one-line) description of the configuration file. It's a good idea to include mention of the game for which the configuration file is written.

`author` - Name of the person or group that created the configuration file, basically for credits.

`threads` - Number of threads to spawn for filtering. Adjust this to compensate for latency if the game doesn't send chat traffic on a separate IP/port. Must be between 2 and 64.

`strip_punctuation` - Whether to strip out all Unicode "Punctuation" group characters prior to regex checking. Disabled unless the value is "true".

`strip_whitespace` - Whether to strip out all Unicode "Separator" group characters (such as both breaking and nonbreaking spaces) prior to regex checking. Disabled unless the value is "true".

`protocol` (followed by number 1-8) - Protocol marker. Can be "tcp" (most commonly) or "udp", or left blank for other protocols. Used to tell the packet diverter what payload to check. Requires also providing `ip` and `port` with the same trailing number.

`ip` (followed by number 1-8) - SOURCE IP to monitor. Must be in standard formats for the IP type, e.g., dotted-quad decimal for IPv4 or longform with colon delimiters for IPv6. This is sanity-checked for formatting, but not functionality, during load. Requires also providing `protocol` and `port` with the same trailing number.

`port` (followed by number 1-8) - SOURCE PORT to monitor. Can be zero if the source port is unknown or changes between connections, but it's a good idea to be as specific as practical with connection details. Requires also providing `protocol` and `ip` with the same trailing number.

`regex` (followed by number 1-16) - First regular expression to compare against packet payloads. Refer to [ICU's Regular Expressions reference](http://userguide.icu-project.org/strings/regexp) for specifics on formatting, metacharacter meanings, etc. NOTE: Overzealous matching leads to false positives and causes legitimate chat traffic to be dropped - see the K-Wall wiki page "Optimizing Regex Filters" for ideas on tuning filters. Requires also providing `weight` with the same trailing number.

IMPORTANT! If checking for an equals sign ("="), use the hex code `\x3d` instead. The config file parser doesn't like finding more than one "=" in a line.

`weight` (followed by number 1-16) - How much weight to assign a successful match for the first regular expression, where a total score of 100 flags a packet as spam and drops it. Use this setting to fine-tune filters by relevance: use 100 for a regex that will never match anything but RMT spam (read: a match is an automatic spam flag), values above 50 for matches that are unusual in normal chat but common in RMT spam, and values below 50 for matches that can occur in both normal chat and spam. Requires also providing `regex` with the same trailing number.

`deob_from` (followed by number, starting with 1) - Character or sequence to deobfuscate by converting to the corresponding `deob-to` entry (with the same trailing number). Note that you can define multiple characters in both `deob_from` and `deob_to`. Start the from/to pairs with 1. This is a dynamic list, so define as many as you need but bear in mind that the longer the list, the longer it takes to process a packet. Requires also providing `deob_to` with the same trailing number.

`deob_to` (followed by number, starting with 1) - Character or sequence to replace matches with deob_from (with the same trailing number). Requires also providing `deob_from` with the same trailing number.

`utf_from` (followed by number, starting with 1) - Set of Unicode characters to deobfuscate by converting to the corresponding `utf_to` entry (with the same trailing number). Note that you can define multiple characters in `utf_from`, and if any one of them is found it will be replaced with the contents of the corresponding `utf_to` entry. Start the from/to pairs with 1. This is a dynamic list, so define as many as you need but bear in mind that the longer the list, the longer it takes to process a packet. Requires also providing `utf_to` with the same trailing number.

`utf_to` (followed by number, starting with 1) - Character or sequence to replace matches with `utf_from` (with the same trailing number). Requires also providing `utf_from` with the same trailing number.
