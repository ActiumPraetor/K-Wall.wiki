# Creating Configuration Files

K-Wall uses a simplified version of the Windows INI file format for configuration information. [Section] headings are not used. Whitespace between the key and the value is not permitted, so "key=value" is good but "key = value" is not. Config files should be saved with standard Windows CRLF end-of-line conventions, and the config file loader/parser is widestring/Unicode aware.

To use a configuration file, pass its filename as a command-line parameter to K-Wall. If you do not provide a path, K-Wall will assume the file is in the same directory as K-Wall's executable.

. . .

Consider this template, which is a usable configuration file for the NCSoft game "Blade and Soul":

    ;  
    ; K*WALL CONFIGURATION FILE TEMPLATE  
    ;  
    ; K*Wall config files are pretty simple, just an INI-esque key=value format, using regular end-of-line  
    ; markers as delineators. Nothing fancy.  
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
    threads=2  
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
    ; is applied. If the weight exceeds 100 after all regex checks are performed, the packet is dropped. So,  
    ; things that are ALWAYS RMT spam can be given a weight of 100+ to flag the packet on that one match alone,  
    ; and things that are less likely to be exclusively RMT spam can be given lower weights. This allows for  
    ; finer granularity in span detection.  
    ;  
    ; As was the case for protocol/ip/port, note the naming convention here: regex2/weight2, etc.  
    ;  
    ; See the K*Wall documentation for details on the regex system being used.  
    ;  
    regex1=(\$|usd[0-9]+?)|([0-9]+?\$|usd)  
    weight1=50  
    regex2=(3w|www|vvvvvv).*(c[o0])  
    weight2=50  
    regex3=([0-9]+?g)  
    weight3=50  
    regex4=(f[a@]st|f[a@]st[e3]r|[i1]n[s5]t[a@]nt).*?(d[e3]l[i1]v[e3]r|d[e3]l[i1]v[e3]ry)  
    weight4=50  
    regex5=([i1]t[e3]m)  
    weight5=50  
    regex6=(p[o0]w[e3]r[-].*[l1][e3]v[e3][l1])  
    weight6=50  
    regex7=([\U000000C0-\U000001FF])  
    weight7=10
    regex8=(font).*(font)
    weight8=100

K-Wall does attempt to sanity-check the config file to an extent during load, but expect to have to stop and restart K-Wall a lot while tweaking regex filters.

. . .

IMPORTANT NOTE ABOUT K-WALL AND REGEX FILTERS

K-Wall performs some preprocessing on incoming packets before performing regex checks. This preprocessing can adversely effect regex functionality if not accounted for.

First, the incoming packet is normalized using Normalization Form KC (NFKC), so regex filters should be aware of possible Unicode conversion/deconstruction. Then, the entire packet is converted to lowercase, so regex filters should be configured with the idea of being case-insensitive. Additionally, configuration files can provide a true value for either (or both) the strip_punctuation or strip_whitespace keys and trigger ICU transliteration to remove punctuation and/or whitespace, so if either or both of these are implemented, again, regex filters will need to accommodate.
 
. . .

The following keys are understood by K-Wall:

`description` - A short (one-line) description of the configuration file. It's a good idea to include mention of the game for which the configuration file is written.

`author` - Name of the person or group that created the configuration file, basically for credits.

`threads` - Number of threads to spawn for filtering. Adjust this to compensate for latency if the game doesn't send chat traffic on a separate IP/port. Must be between 2 and 64.

`strip_punctuation` - Whether to strip out all Unicode "Punctuation" group characters prior to regex checking. Disabled unless the value is "true".

`strip_whitespace` - Whether to strip out all Unicode "Separator" group characters (such as both breaking and nonbreaking spaces) prior to regex checking. Disabled unless the value is "true".

`protocol1` - First protocol marker. Can be "tcp" (most commonly) or "udp", or left blank for other protocols. Used to tell the packet diverter what payload to check. Requires also providing `ip1` and `port1`.

`ip1` - First SOURCE IP to monitor. Must be in standard formats for the IP type, e.g., dotted-quad decimal for IPv4 or longform with colon delimiters for IPv6. This is sanity-checked for formatting, but not functionality, during load. Requires also providing `protocol1` and `port1`.

`port1` - First SOURCE PORT to monitor. Can be zero if the source port is unknown or changes between connections, but it's a good idea to be as specific as practical with connection details. Requires also providing `protocol1` and `ip1`.

`protocol2`,`ip2`,`port2` through `protocol8`,`ip8`,`port8` - Same as the first set but for sets two through eight. All three (protocol_, ip_, and port_) must be provided for each set.

`regex1` - First regular expression to compare against packet payloads. Refer to [ICU's Regular Expressions reference](http://userguide.icu-project.org/strings/regexp) for specifics on formatting, metacharacter meanings, etc. NOTE: Overzealous matching leads to false positives and causes legitimate chat traffic to be dropped - see the K-Wall wiki page "Optimizing Regex Filters" for ideas on tuning filters. Requires also providing `weight1`.

`weight1` - How much weight to assign a successful match for the first regular expression, where a total score of 100 flags a packet as spam and drops it. Use this setting to fine-tune filters by relevance: use 100 for a regex that will never match anything but RMT spam (read: a match is an automatic spam flag), values above 50 for matches that are unusual in normal chat but common in RMT spam, and values below 50 for matches that can occur in both normal chat and spam. Requires also providing `regex1`.

`regex2`,`weight2` through `regex16`,`weight16` - Regex/weight sets two through sixteen. Both (regex_ and weight_) must be provided for each set.
