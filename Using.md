1. Enable MUT feature in your kernel by execution:

 `# sysctl net.ipv4.mut=1`

2. Extend struct mfcctl by adding new field with type uint32_t

`
struct mfcctl {

        ...

        vifi_t  mfcc_parent;                    /* Where it arrived     */

        uint32_t ip;                            /* New field */

        unsigned char mfcc_ttls[MAXVIFS];       /* Where it is going    */

        ...

};`