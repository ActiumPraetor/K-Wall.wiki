# Configuration File Reference

IMPORTANT NOTE: Some entries in a K-Wall configuration file can contain hexadecimal values. There are specific requirements, however, which are as follows:

1. Hexadecimal values MUST begin with either "0x" or "\x", followed by either four or eight hexadecimal digits. Any other amount of digits will not be considered a hexadecimal value, and will instead be treated as plain characters. The digits can be upper- or lowercase - the parser won't really care about case for those.
1. Use "0x003d" or "\x003d" for an equals sign - the parser doesn't like seeing more than equals sign on any line.
1. Use "0x0020" or "\x0020" for a standard ASCII/ANSI space, so the parser doesn't interpret it as a disposable whitespace character.
1. For best results, use hexadecimal notation for all Unicode characters above 0x007F, even though the configuration file has to be encoded in UTF-16LE, which can support Unicode characters directly.

&nbsp;

The following configuration key/value pairs are understood by K-Wall:

`description` - A short (one-line) description of the configuration file. It's a good idea to include mention of the game for which the configuration file is written. This information will be copied to the titlebar of the main K-Wall window once the configuration file has been loaded.

`author` - Name of the person or group that created the configuration file, basically for credits.

&nbsp;

`threads` - Number of threads to spawn for filtering. Adjust this to compensate for latency if the game doesn't send chat traffic on a separate IP/port. Must be between 2 and 64.

&nbsp;

`ignore_start` - How many bytes to skip over at the start of the packet's payload. Use this to skip non-chat portions of a packet, such as control codes, if these are a consistent number of bytes at the start of a chat packet.

&nbsp;

`encoding` - Set this to instruct K-Wall on which Unicode encoding scheme to look for when converting chat packets from streams of bytes into actual text characters. This can be any one of the following:

&nbsp;

> `unknown` - K-Wall will try pretty much everything conversion-wise. (When in doubt, use this.)  
`utf-8` - K-Wall will convert at the byte level, to UTF-8. (Use this for ASCII/ANSI as well.)  
`utf-16le` - K-Wall will convert at the word level to UTF-16LE, little-endian order.  
`utf-16be` - K-Wall will convert at the word level to UTF-16BE, big-endian order.  
`utf-32le` - K-Wall will convert at the dword level to UTF-32LE, little-endian order.  
`utf-32be` - K-Wall will convert at the dword level to UTF-32BE, big-endian order.

When using "unknown" as the value, K-Wall will try all of the other conversions, in order, and the packet dump will include markers to indicate the Unicode conversion type. For example, the dump will start with "utf8", then include the packet's payload after trying a conversion from raw bytes to UTF-8, then "utf16le", then the same bytes converted to UTF-16LE, and so on. For best results and fastest processing time, use this to determine the best single encoding setting for a conversion directly into the Unicode type that shows most clearly in the packet dump.

&nbsp;

`skeletonize` - When set to "yes" K-Wall will run the chat packet through the Unicode skeleton conversion process, which will strip out over 6,000 commonly-confusable "look-alike" Unicode characters, character sequences, and glyphs. The approach uses the method outlined in Unicode Consortium Technical Standard 39 - "Unicode Security Mechanisms." - for more details, [click here](http://www.unicode.org/reports/tr39/#Confusable_Detection).

&nbsp;

`strip_punctuation` - Punctuation symbols to strip, provided as a single non-delimited sequence of characters and/or hexadecimal values. (See the note at the top of this page.)

`strip_whitespace` - Whitespace "characters" to strip, provided as a single non-delimited sequence of characters and/or hexadecimal values. (See the note at the top of this page.)

&nbsp;

`protocol` (followed by number 1-8) - Protocol marker. Can be "tcp" (most commonly) or "udp", or left blank for other protocols. Used to tell the packet diverter what payload to check. Requires also providing `ip` and `port` with the same trailing number.

`ip` (followed by number 1-8) - SOURCE IP to monitor. Must be in standard formats for the IP type, e.g., dotted-quad decimal for IPv4 or longform with colon delimiters for IPv6. This is sanity-checked for formatting, but not functionality, during load. Requires also providing `protocol` and `port` with the same trailing number.

`port` (followed by number 1-8) - SOURCE PORT to monitor. Can be zero if the source port is unknown or changes between connections, but it's a good idea to be as specific as practical with connection details. Requires also providing `protocol` and `ip` with the same trailing number.

&nbsp;

`regex` (followed by number 1-16) - First regular expression to compare against packet payloads. Refer to [ICU's Regular Expressions reference](http://userguide.icu-project.org/strings/regexp) for specifics on formatting, metacharacter meanings, etc. NOTE: Overzealous matching leads to false positives and causes legitimate chat traffic to be dropped - see the K-Wall wiki page "Optimizing Regex Filters" for ideas on tuning filters. Requires also providing `weight` with the same trailing number.

IMPORTANT! If checking for an equals sign ("="), use the hex code `\x3d` instead. The config file parser doesn't like finding more than one "=" in a line. You may also need to use regex-formatted hexadecimal notation for other characters. Please note that the regex format for hexadecimal notation is NOT the same as for other entries in the configuration file, as the regex filters are handled by a different parser.

`weight` (followed by number 1-16) - How much weight to assign a successful match for the first regular expression, where a total score of 100 flags a packet as spam and drops it. Use this setting to fine-tune filters by relevance: use 100 for a regex that will never match anything but RMT spam (read: a match is an automatic spam flag), values above 50 for matches that are unusual in normal chat but common in RMT spam, and values below 50 for matches that can occur in both normal chat and spam. Requires also providing `regex` with the same trailing number.

&nbsp;

`utf_from` (followed by number, starting with 1) - Set of Unicode characters to deobfuscate by converting to the corresponding `utf_to` entry (with the same trailing number). Note that you can define multiple characters in `utf_from`, and if _any one of them_ is found it will be replaced with the contents of the corresponding `utf_to` entry. These entries can contain hexadecimal values - see the note at the top of this page. Start the from/to pairs with 1. This is a dynamic list, so define as many as you need but bear in mind that the longer the list, the longer it takes to process a packet. Requires also providing `utf_to` with the same trailing number.

`utf_to` (followed by number, starting with 1) - Character or sequence to replace matches with `utf_from` (with the same trailing number). Requires also providing `utf_from` with the same trailing number.

&nbsp;

`deob_from` (followed by number, starting with 1) - Character or sequence to deobfuscate by converting to the corresponding `deob-to` entry (with the same trailing number). Note that you can define multiple characters in both `deob_from` and `deob_to`, in which case the entire sequence in `deob_from` must be present in order to trigger a replacement with the entire sequence in `deob_to`. These entries can contain hexadecimal values - see the note at the top of this page. Start the from/to pairs with 1. This is a dynamic list, so define as many as you need but bear in mind that the longer the list, the longer it takes to process a packet. Requires also providing `deob_to` with the same trailing number.

`deob_to` (followed by number, starting with 1) - Character or sequence to replace matches with deob_from (with the same trailing number). Requires also providing `deob_from` with the same trailing number.
