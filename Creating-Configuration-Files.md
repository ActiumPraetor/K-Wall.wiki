# Creating Configuration Files

K-Wall uses a simplified version of the Windows INI file format for configuration information. [Section] headings are not used. Whitespace between the key and the value is not permitted, so "key=value" is good but "key = value" is not. Config files should be saved with standard Windows CRLF end-of-line conventions, and the config file loader/parser is widestring/Unicode aware.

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
    weight=50  
    regex6=(p[o0]w[e3]r[-].*[l1][e3]v[e3][l1])  
    weight6=50  
    regex7=([\U000000C0-\U000001FF])  
    weight7=10

K-Wall does attempt to sanity-check the config file during load, but expect to have to stop and restart K-Wall a lot while tweaking regex filters.
