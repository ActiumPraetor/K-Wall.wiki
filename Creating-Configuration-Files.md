Have a game you love to play that gets spammed by RMT? Don't have a configuration file for using K-Wall to block said spam? Well now, let's just deal with this, shall we?

K-Wall uses a simplified version of the Windows INI file format for configuration information. [Section] headings are not used. Whitespace between the key and the value is not permitted, so "key=value" is good but "key = value" is not. Config files should be saved with standard Windows CRLF end-of-line conventions, and the config file loader/parser is widestring/Unicode aware.

To use a configuration file, pass its filename as a command-line parameter to K-Wall. If you do not provide a path, K-Wall will assume the file is in the same directory as K-Wall's executable.

&nbsp;

**Tools You'll Need**

In order to successfully roll a custom config file, you'll need a few things:

* A decent text editor that supports Unicode UTF16-LE encoding format. Surprisingly enough, Windows' Notepad can do this - in the save-file dialog, change the encoding setting to Unicode. Other popular options that can do the deed include [Notepad++](https://notepad-plus-plus.org/) and ConTEXT (whose website is strangely down, as of this writing).
* A connection monitor that can show both IP addresses and the process using them. You can use Windows' network status tool for this (e.g., type "netstat -b" at an elevated command prompt), but a better choice is [TCPview](https://technet.microsoft.com/en-us/sysinternals/bb897437) because it updates continuously, shows more details, and is easier to read.
* A packet sniffer with filtration capability. Naturally, [Wireshark](https://www.wireshark.org/) springs to mind - it's more than adequate for this task and it's a free download.
* A duplicate copy of BlankTemplate.kcf to edit. If you edited your copy, grab another one out of the Github repo.
* A little time and patience.

&nbsp;

**The Blank Template**

Consider the blank template that comes with the K-Wall source:

    ; NOTE: This file must be saved as UTF-16LE in order to load properly into K*Wall. If using Notepad, 
    ; change the "Encoding" setting to "Unicode" (but NOT to "Unicode big endian").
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

    description=Describe me!
    author=Proclaim your name!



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

    ignore_start=0



    ;
    ; Encoding lets K*Wall know what version of Unicode to expect from the incoming packets. This must be
    ; one of the following:
    ;
    ;   unknown - K*Wall will try pretty much everything conversion-wise. (When in doubt, use this.)
    ;   utf-8 - K*Wall will convert at the byte level. (Use this for ASCII/ANSI as well.)
    ;   utf-16le - K*Wall will convert at the word level, little-endian order.
    ;   utf-16be - K*Wall will convert at the word level, big-endian order.
    ;   utf-32le - K*Wall will convert at the dword level, little-endian order.
    ;   utf-32be - K*Wall will convert at the dword level, big-endian order.
    ;

    encoding=unknown



    ;
    ; Skeletonize the incoming packet payload. This strips Unicode confusables (look-alike
    ; characters) as per the list of confusables published by the Unicode Consortium. This setting
    ; will probably always be "yes" as there shouldn't be any real reason to not use it.
    ; 

    skeletonize=yes



    ;
    ; Remove punctuation and/or whitespace prior to regex checking. The following caveats apply:
    ;
    ;  1. Hexadecimal values MUST begin with either "0x" or "\x", followed by either four
    ;     or eight hexadecimal digits. Any other amount of digits will not be considered a 
    ;     hexadecimal value, and will instead be treated as plain characters. The digits can be 
    ;     upper- or lowercase - the parser won't really care about case for those.
    ;  2. Use "0x003d" or "\x003d" for an equals sign - the parser doesn't like seeing more than
    ;     equals sign on any line.
    ;  3. Use "0x0020" or "\x0020" for a standard ASCII/ANSI space, so the parser doesn't interpret
    ;     it as a disposable whitespace character.
    ;  4. For best results, use hexadecimal notation for all Unicode characters above 0x007F, even
    ;     though this file has to be encoded in UTF-16LE, which can support Unicode characters 
    ;     directly.
    ;

    strip_punctuation=\x0021\x0022\x0023\x0025\x0026\x0027\x0028\x0029\x002a\x002b\x002c\x002d\x002e\x002f\x003a\x003b\x003c\x003e\x003f\x0040\x005b\x005c\x005d\x005e\x005f\x0060\x007b\x007c\x007d\x007e\x007f
    strip_whitespace=\x0020\x1680\x180E\x2028\x2029\x00A0\x2000\x2001\x2002\x2003\x2004\x2005\x2006\x2007\x2008\x2009\x200A\x202F\x205F



    ;
    ; K*Wall supports multiple IP/port/protocol combinations (to an extent). You can define up to 8 sets of
    ; protocol, source IP address, and source port. ALWAYS use the same naming convention, e.g., protocol3,
    ; ip3, and port3 as the third set, no leading zeroes, start with 1. Port HAS to be specified but can be 
    ; zero, which means we'll check packets on any port from the given IP.
    ;

    protocol1=tcp
    ip1=127.0.0.1
    port1=0



    ;
    ; You can define up to 16 sets of regex and weight. If the regex matches a packet's payload, the weight
    ; is applied. If the total weight exceeds 100 after all regex checks are performed, the packet is dropped. 
    ; So, things that are ALWAYS spam can be given a weight of 100+ to flag the packet on that one match alone,
    ; and things that are less likely to be exclusively RMT spam can be given lower weights. This allows for 
    ; finer granularity in span detection.
    ;
    ; IMPORTANT! K*Wall automatically converts all text to lowercase. Write your filters accordingly.
    ;
    ; IMPORTANT! If checking for an equals sign ("="), use the hex code "\x3d" instead. The config file parser 
    ; doesn't like finding more than one "=" in a line.
    ;
    ; IMPORTANT! The parser does NOT process regex entries the same way as it does punctuation and
    ; whitespace characters. Use standard regex rules for such notation.
    ;
    ; As was the case for protocol/ip/port, note the naming convention here: regex2/weight2, etc.
    ;
    ; See the K*Wall documentation for details on the regex system being used.
    ;

    regex1=([0-9lo].?u.?[s5].?d)|(u.?[s5].?d.?[0-9lo])|(\x24.?[0-9lo])
    weight1=50
    regex2=(g.?[o0].?[l1].?d)
    weight2=50
    regex3=([i1].?t.?[e3].?m)
    weight3=50
    regex4=(3w)|(([w"vv"].?){3})
    weight4=50
    regex5=(c.?[o0].?m)
    weight5=50
    regex6=(d.?[e3].?[l1].?[i1].?v.?[e3].?r)
    weight6=50
    regex7=([\u00C0-\U0010ffff]{3,})
    weight7=50
    regex8=([\u0100-\u07FF]{3,})
    weight8=50



    ;
    ; Unicode deobfuscation allows K*Wall to convert Unicode characters being used to obfuscate spam so it 
    ; dodges detection, yet still looks enough like the intended advertisement to be effective. A simple
    ; example is using ".CØ𝔪" for ".com" This can also be tweaked to deal with games that don't render 
    ; Unicode characters in a way that's consistent with the standard.
    ; 
    ; Any one symbol provided in "utf_from" will be replaced with the (usually single) symbol in
    ; the matching "utf_to". Use "\x00" in "utf_toX" to remove characters in "utf_fromX" instead 
    ; of replacing them.
    ;
    ; This is a dynamic array, without a preset limit on the number of entries, but the more you have 
    ; the longer it'll take to process a packet, so try to keep it reasonable (say, below 100 entries).
    ;
    ; K*Wall will perform these conversions prior to stripping whitespace/punctuation.
    ;
    ; As was the case for "strip_punctuation" and "strip_whitespace", the following rules apply:
    ;
    ;  1. Hexadecimal values MUST begin with either "0x" or "\x", followed by either four
    ;     or eight hexadecimal digits. Any other amount of digits will not be considered a 
    ;     hexadecimal value, and will instead be treated as plain characters. The digits can be 
    ;     upper- or lowercase - the parser won't really care about case for those.
    ;  2. Use "0x003d" or "\x003d" for an equals sign - the parser doesn't like seeing more than
    ;     equals sign on any line.
    ;  3. Use "0x0020" or "\x0020" for a standard ASCII/ANSI space, so the parser doesn't interpret
    ;     it as a disposable whitespace character.
    ;  4. For best results, use hexadecimal notation for all Unicode characters above 0x007F, even
    ;     though this file has to be encoded in UTF-16LE, which can support Unicode characters 
    ;     directly.
    ;

    utf_from1=\x0101\x0103\x0105\x0251\x03B1\x0430\x237A\x0001D41A\x0001D44E\x0001D482\x0001D4B6\x0001D4EA\x0001D51E\x0001D552\x0001D586\x0001D5BA\x0001D5EE\x0001D622\x0001D656\x0001D68A\x0001D6C2\x0001D6FC\x0001D736\x0001D770\x0001D7AA\xFF41
    utf_to1=a
    utf_from2=\x0184\x042C\x13CF\x15AF\x0001D41B\x0001D44F\x0001D483\x0001D4B7\x0001D4EB\x0001D51F\x0001D553\x0001D587\x0001D5BB\x0001D5EF\x0001D623\x0001D657\x0001D68B
    utf_to2=b
    utf_from3=\x0107\x0109\x010b\x010d\x03F2\x0441\x1D04\x217D\x2CA5\x0001043D\x0001D41C\x0001D450\x0001D484\x0001D4B8\x0001D4EC\x0001D520\x0001D554\x0001D588\x0001D5BC\x0001D5F0\x0001D624\x0001D658\x0001D68C\xFF43
    utf_to3=c
    utf_from4=\x010f\x0111\x216E\x15DE\x15EA\x13A0\xA4D3\x2145\x0001D403\x0001D437\x0001D46B\x0001D49F\x0001D4D3\x0001D507\x0001D53B\x0001D56F\x0001D5A3\x0001D5D7\x0001D60B\x0001D63F\x0001D673
    utf_to4=d
    utf_from5=\x00e8\x00e9\x00ea\x00eb\x0451\x0113\x0115\x0117\x0119\x011b\xFF25\x2D39\x0395\x0415\x13AC\xA4F0\x2130\x0001D404\x0001D438\x0001D46C\x0001D4D4\x0001D508\x0001D53C\x0001D570\x0001D5A4\x0001D5D8\x0001D60C\x0001D640\x0001D674\x0001D6AC\x0001D6E6\x0001D720\x0001D75A\x0001D794\x22FF
    utf_to5=e
    utf_from6=\x15B4\x03DC\xA4DD\x2131\x0001D405\x0001D439\x0001D46D\x0001D4D5\x0001D509\x0001D53D\x0001D571\x0001D5A5\x0001D5D9\x0001D60D\x0001D641\x0001D675\x0001D7CA
    utf_to6=f
    utf_from7=\x011d\x011f\x0121\x0123\x050C\x13C0\x13F3\xA4D6\x0001D406\x0001D43A\x0001D46E\x0001D4A2\x0001D4D6\x0001D50A\x0001D53E\x0001D572\x0001D5A6\x0001D5DA\x0001D60E\x0001D642\x0001D676
    utf_to7=g
    utf_from8=\x0125\x0127\xFF28\x157C\x0397\x041D\x13BB\x2C8E\xA4E7\x210B\x210C\x210D\x0001D407\x0001D43B\x0001D46F\x0001D4D7\x0001D573\x0001D5A7\x0001D5DB\x0001D60F\x0001D643\x0001D677\x0001D6AE\x0001D6E8\x0001D722\x0001D75C\x0001D796
    utf_to8=h
    utf_from9=\x00ec\x00ed\x00ee\x00ef\x0129\x012b\x012d\x012f\x0196\x01C0\x2160\x217C\xFF29\xFF4C\x05D5\x05DF\x2D4F\x0399\x0406\x04C0\x07CA\x2C92\xA4F2\x2110\x2111\x2113\xD408\xD425\xD43C\xD459\xD470\xD48D\xD4C1\xD4D8\xD4F5\xD529\xD540\xD55D\xD574\xD591\xD5A8\xD5C5\xD5DC\xD5F9\xD610\xD62D\xD644\xD661\xD678\xD695\xD6B0\xD6EA\xD724\xD75E\xD798\x2223\xFFE8
    utf_to9=i
    utf_from10=\x0135\xFF2A\x148D\x0408\x13AB\x13E7\xA4D9\x0001D409\x0001D43D\x0001D471\x0001D4A5\x0001D4D9\x0001D50D\x0001D541\x0001D575\x0001D5A9\x0001D5DD\x0001D611\x0001D645\x0001D679
    utf_to10=j
    utf_from11=\x0137\x0138\x212A\xFF2B\x039A\x041A\x13E6\x2C94\xA4D7\x0001D40A\x0001D43E\x0001D472\x0001D4A6\x0001D4DA\x0001D50E\x0001D542\x0001D576\x0001D5AA\x0001D5DE\x0001D612\x0001D646\x0001D67A\x0001D6B1\x0001D6EB\x0001D725\x0001D75F\x0001D799
    utf_to11=k
    utf_from12=\x013a\x013c\x013e\x0140\x0142\x216C\x14AA\x13DE\x2CD0\xA4E1\x2112\x0001D40B\x0001D43F\x0001D473\x0001D4DB\x0001D50F\x0001D543\x0001D577\x0001D5AB\x0001D5DF\x0001D613\x0001D647\x0001D67B
    utf_to12=l
    utf_from13=\x043c\x216F\xFF2D\x15F0\x039C\x041C\x03FA\x13B7\x2C98\xA4DF\x2133\x0001D40C\x0001D440\x0001D474\x0001D4DC\x0001D510\x0001D544\x0001D578\x0001D5AC\x0001D5E0\x0001D614\x0001D648\x0001D67C\x0001D6B3\x0001D6ED\x0001D727\x0001D761\x0001D79B
    utf_to13=m
    utf_from14=\x0144\x0146\x0148\x0149\x014b\xFF2E\x039D\x2C9A\xA4E0\x2115\x0001D40D\x0001D441\x0001D475\x0001D4A9\x0001D4DD\x0001D511\x0001D579\x0001D5AD\x0001D5E1\x0001D615\x0001D649\x0001D67D\x0001D6B4\x0001D6EE\x0001D728\x0001D762\x0001D79C
    utf_to14=n
    utf_from15=\x00f2\x00f3\x00f4\x00f5\x00f6\x00f8\x014d\x014f\x0151\x03c3\x043e\x2019\x02c9\x0336\x0335\x019F\x03B8\x2D31\x0398\x04E8\x0472\x13BE\x03D1\x03F4\x0001D6AF\x0001D6B9\x0001D6C9\x0001D6DD\x0001D6E9\x0001D6F3\x0001D703\x0001D717\x0001D723\x0001D72D\x0001D73D\x0001D751\x0001D75D\x0001D767\x0001D777\x0001D78B\x0001D797\x0001D7A1\x0001D7B1\x0001D7C5\x2296\x229D\x236C
    utf_to15=o
    utf_from16=\xFF30\x146D\x03A1\x0420\x13E2\x2CA2\xA4D1\x2119\x0001D40F\x0001D443\x0001D477\x0001D4AB\x0001D4DF\x0001D513\x0001D57B\x0001D5AF\x0001D5E3\x0001D617\x0001D64B\x0001D67F\x0001D6B8\x0001D6F2\x0001D72C\x0001D766\x0001D7A0
    utf_to16=p
    utf_from17=\x211A\x0001D410\x0001D444\x0001D478\x0001D4AC\x0001D4E0\x0001D514\x0001D57C\x0001D5B0\x0001D5E4\x0001D618\x0001D64C\x0001D680
    utf_to17=q
    utf_from18=\x0155\x0157\x0159\x01A6\x1587\x13A1\x13D2\xA4E3\x211B\x211C\x211D\x0001D411\x0001D445\x0001D479\x0001D4E1\x0001D57D\x0001D5B1\x0001D5E5\x0001D619\x0001D64D\x0001D681
    utf_to18=r
    utf_from19=\x015b\x015d\x015f\x0161\xFF33\x0405\x054F\x13D5\x13DA\xA4E2\x0001D412\x0001D446\x0001D47A\x0001D4AE\x0001D4E2\x0001D516\x0001D54A\x0001D57E\x0001D5B2\x0001D5E6\x0001D61A\x0001D64E\x0001D682
    utf_to19=s
    utf_from20=\x0163\x0165\x0167\xFF34\x03A4\x0422\x13A2\x2CA6\xA4D4\x0001D413\x0001D447\x0001D47B\x0001D4AF\x0001D4E3\x0001D517\x0001D54B\x0001D57F\x0001D5B3\x0001D5E7\x0001D61B\x0001D64F\x0001D683\x0001D6BB\x0001D6F5\x0001D72F\x0001D769\x0001D7A3\x27D9
    utf_to20=t
    utf_from21=\x00f9\x00fa\x00fb\x00fc\x0169\x016b\x016d\x016f\x0171\x0173\x144C\x054D\xA4F4\x0001D414\x0001D448\x0001D47C\x0001D4B0\x0001D4E4\x0001D518\x0001D54C\x0001D580\x0001D5B4\x0001D5E8\x0001D61C\x0001D650\x0001D684
    utf_to21=u
    utf_from22=\x2164\x142F\x2D38\x0474\x13D9\xA4E6\x0001D415\x0001D449\x0001D47D\x0001D4B1\x0001D4E5\x0001D519\x0001D54D\x0001D581\x0001D5B5\x0001D5E9\x0001D61D\x0001D651\x0001D685
    utf_to22=v
    utf_from23=\x0175\x0448\x0449\x051C\x13B3\x13D4\xA4EA\x0001D416\x0001D44A\x0001D47E\x0001D4B2\x0001D4E6\x0001D51A\x0001D54E\x0001D582\x0001D5B6\x0001D5EA\x0001D61E\x0001D652\x0001D686
    utf_to23=w
    utf_from24=\x2169\xFF38\x2D5D\x03A7\x0425\x2CAC\xA4EB\x0001D417\x0001D44B\x0001D47F\x0001D4B3\x0001D4E7\x0001D51B\x0001D54F\x0001D583\x0001D5B7\x0001D5EB\x0001D61F\x0001D653\x0001D687\x0001D6BE\x0001D6F8\x0001D732\x0001D76C\x0001D7A6\x166D
    utf_to24=x
    utf_from25=\x00ff\x0177\xFF39\x03A5\x04AE\x13A9\x13BD\x2CA8\xA4EC\x03D2\x0001D418\x0001D44C\x0001D480\x0001D4B4\x0001D4E8\x0001D51C\x0001D550\x0001D584\x0001D5B8\x0001D5EC\x0001D620\x0001D654\x0001D688\x0001D6BC\x0001D6F6\x0001D730\x0001D76A\x0001D7A4
    utf_to25=y
    utf_from26=\xFF3A\x0396\x13C3\xA4DC\x2124\x2128\x0001D419\x0001D44D\x0001D481\x0001D4B5\x0001D4E9\x0001D585\x0001D5B9\x0001D5ED\x0001D621\x0001D655\x0001D689\x0001D6AD\x0001D6E7\x0001D721\x0001D75B\x0001D795
    utf_to26=z
    utf_from27=\x09E6\x0B66\x3007\x07C0\x0001D7CE\x0001D7D8\x0001D7E2\x0001D7EC\x0001D7F6
    utf_to27=0
    utf_from28=\x0001D7CF\x0001D7D9\x0001D7E3\x0001D7ED\x0001D7F7
    utf_to28=1
    utf_from29=\x01A7\xA75A\x14BF\x03E8\xA644\x0001D7D0\x0001D7DA\x0001D7E4\x0001D7EE\x0001D7F8
    utf_to29=2
    utf_from30=\x01B7\x021C\xA76A\x0417\x04E0\x0545\x2CCC\x0001D7D1\x0001D7DB\x0001D7E5\x0001D7EF\x0001D7F9
    utf_to30=3
    utf_from31=\x13CE\x0001D7D2\x0001D7DC\x0001D7E6\x0001D7F0\x0001D7FA
    utf_to31=4
    utf_from32=\x01BC\x0001D7D3\x0001D7DD\x0001D7E7\x0001D7F1\x0001D7FB
    utf_to32=5
    utf_from33=\x0431\x2CD2\x0001D7D4\x0001D7DE\x0001D7E8\x0001D7F2\x0001D7FC
    utf_to33=6
    utf_from34=\x0001D7D5\x0001D7DF\x0001D7E9\x0001D7F3\x0001D7FD
    utf_to34=7
    utf_from35=\x0222\x0223\x09EA\x0A6A\x0B03\x0001D7D6\x0001D7E0\x0001D7EA\x0001D7F4\x0001D7FE
    utf_to35=8
    utf_from36=\xA76E\x09ED\x0A67\x0B68\x2CCA\x0001D7D7\x0001D7E1\x0001D7EB\x0001D7F5\x0001D7FF
    utf_to36=9



    ;
    ; Multiple-character deobfuscation allows K*Wall to convert commonly-seen multi-character squences that are
    ; used by RMT to look like other characters but still evade filters. A classic example of this is to represent
    ; ".com" in an URL as . ( () |\/| Whatever sequence is in "deob_fromX" gets replaced with "deob_toX". Use
    ; "\x00" in "deob_toX" to remove characters in "deob_fromX" instead of replacing them.
    ; 
    ; Note that these will be processed in order, so order matters. For example, convert "()" to "o" BEFORE
    ; converting "(" to "c", or you'll have to convert "c)" to "o" later, which would seem nonsensical. 
    ;
    ; This is a dynamic array, without a preset limit on the number of entries, but the more you have the longer
    ; it'll take to process a packet, so try to keep it reasonable (say, below 100 entries).
    ;
    ; K*Wall will perform these conversions prior to stripping whitespace/punctuation, but AFTER handling
    ; single Unicode character conversions (the "utf_from"/"utf_to" set, above).
    ;
    ; As was the case for "strip_punctuation" and "strip_whitespace", the following rules apply:
    ;
    ;  1. Hexadecimal values MUST begin with either "0x" or "\x", followed by either four
    ;     or eight hexadecimal digits. Any other amount of digits will not be considered a 
    ;     hexadecimal value, and will instead be treated as plain characters. The digits can be 
    ;     upper- or lowercase - the parser won't really care about case for those.
    ;  2. Use "0x003d" or "\x003d" for an equals sign - the parser doesn't like seeing more than
    ;     equals sign on any line.
    ;  3. Use "0x0020" or "\x0020" for a standard ASCII/ANSI space, so the parser doesn't interpret
    ;     it as a disposable whitespace character.
    ;  4. For best results, use hexadecimal notation for all Unicode characters above 0x007F, even
    ;     though this file has to be encoded in UTF-16LE, which can support Unicode characters 
    ;     directly.
    ;

    deob_from1=(dot)
    deob_to1=.
    deob_from2=/\/\
    deob_to2=m
    deob_from3=|\/|
    deob_to3=m
    deob_from4=\/\/
    deob_to4=w
    deob_from5=|/\|
    deob_to5=m
    deob_from6=()
    deob_to6=o
    deob_from7=\/
    deob_to7=v


K-Wall does attempt to sanity-check the config file to an extent during load, but expect to have to stop and restart K-Wall a lot while tweaking regex filters.

&nbsp;

**IMPORTANT NOTE ABOUT K-WALL AND REGEX FILTERS**

K-Wall performs some preprocessing on incoming packets before performing regex checks. This preprocessing can adversely effect regex functionality if not accounted for.

First, the incoming packet is normalized using Normalization Form KC (NFKC), so regex filters should be aware of possible Unicode conversion/deconstruction. Then, the entire packet is converted to lowercase, so regex filters should be configured with the idea of being case-insensitive. 

Additionally, configuration files can provide character values for the strip_punctuation and strip_whitespace keys and trigger the removal of specific punctuation and/or whitespace characters, so again, regex filters will need to accommodate. Generally speaking, it's a good idea to NOT strip out currency symbols and the equals sign via strip_punctuation (and the default template configuration file won't do so), and then use a regex filter to check for these, as regular chat usually doesn't include an equals sign and a dollar sign but RMT spam often does.

Finally, K*Wall includes powerful deobfuscation tools, including a configurable multiple-character converter (for doing things like converting "()" to "o") and a powerful Unicode deobfuscator for removing confusables (for doing things like converting "" to "m"). Both of these run before regex checking, and can be used to pre-screen certain types of anti-filter obfuscation on the part of RMT spammers.

&nbsp;

**The Process**

Basically, what you're going to be doing is twofold.

First, you'll need to discover the IP address(es) and port(s) the game uses for chat traffic.

Second, and this is pretty important, you'll need to determine if the game sends chat text to the client in any encoding that isn't encrypted or compressed - if the chat text is human-readable in the packet dump the sniffer displays, K-Wall can work with it. (NOTE: compressed-packet decompression is on the list of things we'd like to add. So this paragraph may change somewhat.) Some games don't transmit chat in plain format - the chat traffic is either compressed or encrypted by the server, or the chat is included with regular game command and control traffic in some form of data bundle - and K-Wall cannot work with those games because of this. (Rift is a good example - the server sends data in bursts that include chat text, nearby characters' movements, and so on.)

Determining the IP(s) the game is using is pretty easy thanks to TCPview, which shows every open connection, what the endpoints are (both remotely and on your end), and what process is using it. All you'll need to do with TCPview is launch it and find the game client in the list.

Essentially, you'll want to launch and log into the game, fire up TCPview, and see which IPs to which the game is connected. Then, fire up your packet sniffer and filter by each IP, one at a time, while looking to see if any packets' contents match what shows up on chat. Some games will use one IP for chat and one for game data like player movements, others will use multiple IPs for different types of chat (Blade and Soul does this, for example), and others will use a single IP for everything. At any rate, note the IP(s) and port(s) that carry chat traffic and what protocol they use (which will likely be tcp) - those will be your IP/port/protocol combination(s) for the configuration file.

When you edit the copy of the template configuration file, leave the "encoding" setting on "unknown" so K-Wall will try all permutations.

&nbsp;

**Getting K-Wall To Watch Chat**

Once you have however many IP/port/protocol combinations you need written to the config file, and once you've saved the changes you made, you should be able to fire up K-Wall using that configuration file, and if all goes well, chat traffic should start showing on K-Wall's display as well as in-game.

If, within each packet dump, you see glimpses of readable chat text in a sea of dots, backtrack to the nearest instance of "utf" followed by an indicator of the UTF encoding type, e.g., "utf16le" for UTF-16LE. You'll want to edit the configuration file and change the "encoding" setting accordingly.

&nbsp;

**Now That K-Wall Is Watching...**

If you have reached this point, and K-Wall is actively watching chat that you can see in its display, it's time to adjust filters. This has to be done on a game-by-game basis. 

Crafting workable regex filters is an art form unto itself, so we'll leave that as an exercise for its own discussion thread.

That having been said, the template does include a handful of basic regex filters that might work out-of-the-box, although one in particular, the second one in the template - "(g.?[o0].?[l1].?d)" - will probably need to be changed to suit the game's currency. For example, since the Final Fantasy series uses "gil," changing to "(g.?[i1].?[l1])" might be more suitable. Just bear in mind that K-Wall attempts to convert all incoming text to lowercase, and attempts to strip out whitespace and punctuation, before filtering.

K-Wall's Unicode confusables conversion should take care of much of the obfuscation RMT spammers use, but don't be surprised if you have to add a new character's hexadecimal value to the configuration file's list of "utf_from"/"utf_to" entries for a given lookalike letter.

&nbsp;

**Or, You Know, Ask Someone Else Very Nicely...**

If this seems like more than you want to deal with, post a polite request in the subreddit. Someone may well decide to see what they can whip up to shut down the RMT spamfest in that particular game. If someone does come to the rescue, be sure to reward them for their efforts! 
