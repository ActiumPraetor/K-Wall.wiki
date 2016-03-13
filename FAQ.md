# FAQ

### K-Wall and Supported Games

I downloaded and launched K-Wall, and the amount of RMT spam dropped like a rock, but some still got through!
> Welcome to the arms race: goldsellers are constantly updating their spam to try to get past any automated detection the game operators and individual users might be using, and this includes K-Wall. You can bet your last gold piece that goldsellers are even testing their spam against K-Wall specifically. So, some spam will likely get through every now and then, and K-Wall's filters and deobfuscation settings will need to be tweaked from time to time to compensate for goldsellers' efforts.  
>  
> That having been said, some filter tactics are brutally effective against RMT spam. For example, detecting certain Unicode ranges common to spam but never seen in normal chat conversations. Or detecting chat commands that normal users never use, such as an unusual number of emoticons. North American players can usually have a lot of success by watching for the entire Unicode range above the characters used for English/Spanish text.  
>  
> 100% detection with 0% false positives is for all intents and purposes impossible, but K-Wall can be configured to be extremely effective - some spam might get through but one every now and then beats continuous scrolling chat any day.

Isn't using a third-party tool like K-Wall a violation of a game's terms of service or acceptable-use policy?
> K-Wall is a network security tool, specifically a purpose-specific application firewall, and does not connect to any game in any way, nor does K-Wall modify game data packets. As such, K-Wall is **not** a "third-party tool" in any meaningful sense as relates to games, and a game's ToS/AUP has no bearing on its use. That said, some game companies will likely insist that K-Wall is unacceptable (usually because of being embarrassed that someone else has a semi-workable solution to a problem they can't or won't solve), and to them, we say "either get your act together and block RMT spam yourselves, or start telling users they also cannot run firewalls."

Does K-Wall support paid games or just free-to-play?
> K-Wall doesn't care what the game's licensing or subscription model is, it only cares about whether it can see the game's chat traffic. Basically, K-Wall should be usable with any game that transmits chat text separately from game logic and in uncompressed and unencrypted form. Games that send large packaged bundles of data, with chat traffic included, won't work. Nor will games that encrypt or compress chat traffic.

Can't K-Wall be used to cheat?
> K-Wall is a firewall, not a cheat tool. Nothing in K-Wall's code allows for packets to be modified or for packets not sent from game servers to be injected. All it's doing is inspecting packets for RMT spam and dropping them as necessary.

There's already a tool that does what K-Wall does, so why should I use K-Wall?
> K-Wall is open-source, so you can inspect its program code. It's also game-agnostic and should be usable for tons of different games instead of only being usable with one or a few. Also, game updates shouldn't affect K-Wall in the slightest unless the update does something extraordinary to how the game handles chat.

&nbsp;

### Downloading & Using K-Wall

I ran K-Wall and it just complains about needing a configuration file. What gives?
> Edit "launch.bat" and change the configuration file setting. Then, use "launch.bat" to start K-Wall. Or, if you like using shortcuts, just create a shortcut to K-Wall, edit its properties, check the "run as administrator" option, and add the configuration file's name to the end of the shortcut.

I ran K-Wall and it just complains about needing to be run as an administrator. What gives?
> Try right-clicking the "launch.bat" or the shortcut you created above, and picking "Run As Administrator."

K-Wall contains a virus!
> Grab the source code and compile it yourself. If you still see a virus warning, you probably need a better anti-malware product.

What's with all the weird text I keep seeing whenever K-Wall handles a packet?
> Unless you specifically tell it what Unicode format to use, K-Wall tries to convert incoming packets into several flavors of Unicode, and some of these conversions will fail. The result of a failed conversion of ANSI text to UTF-16BE, for example, will be lots of Chinese characters. K-Wall doesn't care about any of this - the regex flters will catch only what they need to catch.

K-Wall is using a LOT of CPU while running.
> K-Wall is coded to use whatever processing power it needs whenever it needs to do so, and idle otherwise. So you might see K-Wall's CPU usage jump all over the place.  
>  
> If the game sends a lot of traffic over the same IP, K-Wall may have a lot of packets to wade through. Try using a packet sniffer (e.g., Wireshark) to see if the chat traffic comes from a specific port, and if so, edit the configuration file to change the port number for that IP from zero to the specific port. That should reduce the amount of packet traffic K-Wall has to handle. Changing the number of threads in the configuration file may also help.

K-Wall is making my game lag.
> Try increasing the number of threads in the configuration file (i.e., if it's 4, try 6 or 8). Also, consider using bypass mode for critical events like boss fights, as this reduces processing lag to nearly zero at the risk of allowing spam through unfiltered.

There's no configuration file for _insert_game_name_here_!
> If you feel comfortable in doing so, try making one! Use a tool like Wireshark to figure out what IP address(es) the game uses to send chat, and use the blank template file to build a new configuration file. Once you're happy with how well it works (and remember, the goal is minimal false positives and maximum caught spam!) consider posting it in "issues" with a "configuration file" label, and if it passes our tests we'll include it with the K-Wall distribution and credit you accordingly!  
>  
> Or, if all this is a bit outside your comfort zone or area of expertise, submit a request for it on Github.

&nbsp;

### Creating Regex Filters and Custom Deobfuscation Settings

The game I'm playing sends chat as ASCII/ANSI. Why does the packet dump contain all sorts of other characters?
> Unless told to use a specific Unicode format, K-Wall attempts to capture workable text regardless of encoding and codepage settings, and doesn't need BOMs to do so. It does this by trying to convert incoming text into a single Unicode string on a byte-by-byte basis, and conversions that don't work cleanly will produce garbage characters that can be ignored. For example, if the incoming chat text is UTF16-LE, the UTF-16BE conversion will turn English text into glyphs for various other languages like Chinese. The rule of thumb when setting up filters is to ignore this other stuff and build filters around the text that comes in cleanly.  
>  
> If your configuration file instructs K-Wall to use an incorrect Unicode format (e.g., UTF-16BE when the game sends UTF-16LE), you'll also get a bunch of garbage and your filters won't work properly.

I want to tweak my filter settings but the text scrolls by so fast it's tough to keep up with. Can I slow the scroll rate down?
> Open the "logs" directory and grab a log file. Everything K-Wall shows on-screen is written to a log file, including each packet dump.

I want to trap Unicode characters outside the usual Latin range, but K-Wall throws so much extra junk into each dump it's hard to make that work. How can I compensate for this?
> Concentrate only on character codepoint ranges that are relevant to your regional language, and don't try to cast an overly wide net. For example, trying to capture everything above 255 may produce loads and loads of matches, due to K-Wall's BOM-less "try all options" Unicode conversion capability, but capturing 255-1023 accurately (e.g., ([\u0100-\u0FFF]) should be pretty easy.

My favorite game has a big problem with spammers using oddball characters that look like normal characters but have things like accent marks, etc. How can I write a filter to handle these?
> This actually has a name: "confusables." A "confusable" is a character that looks like another character, such as a zero and an uppercase Latin "O." K-Wall has a confusables replacement system built-in, so you'll need to create utf_from/utf_to entries in your configuration file and convert the lookalikes into ordinary regex-catchable characters.

&nbsp;

### K-Wall Development

I'd like to help with K-Wall.
> Excellent! Do a pull request and start participating!

Why hasn't my push been merged?
> K-Wall's codebase is scrutinized to ensure nothing bad is slipped in. This takes time. Also, some proposed changes may not be in line with planned development or may take things in a direction that could make planned development tougher, in which case you might receive a request to modify your changes accordingly.

&nbsp;

### Supporting The K-Wall Project

I want to help but I'm not a programmer. How can I help?
> The big thing any small open-source project will always need is financial support. Development takes time, and if the developers also have jobs that's time they have to spend on earning instead of working on the project. If you can contribute a donation of funds, that would be wonderful -  we're preparing donation avenues via PayPal, Amazon Payments, and Patreon.  
>  
> If you can't contribute financially, or don't feel comfortable doing so, help spread the word about K-Wall. Just knowing something like K-Wall exists would be helpful for players of scores of games that are afflicted with pervasive RMT spam.

&nbsp;

### Licensing and Legal

I'd like to use some of the K-Wall source code in my product, but it won't be open-source so I can't use the LGPL. Is K-Wall available under some other license?
> We do have other options for licensing K-Wall if you're working on a closed-source commercial project. Contact us with details on your project and we'd be happy to help where we can.
