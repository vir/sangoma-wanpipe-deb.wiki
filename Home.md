Welcome to the sangoma-wanpipe-deb wiki!

# Wanpipe configuration
/etc/wanpipe/wanpipe1.conf
```
[devices]
wanpipe1 = WAN_AFT_TE1, Comment

[interfaces]
w1g1 = wanpipe1, , API, Comment
w1g2 = wanpipe1, , TDM_VOICE_API, Comment

[wanpipe1]
CARD_TYPE       = AFT
S514CPU         = A^D
CommPort        = PRI
AUTO_PCISLOT    = NO
PCISLOT         = 4
PCIBUS          = 2
FE_MEDIA        = E1
FE_LCODE        = HDB3
FE_FRAME        = CRC4
FE_LINE         = 1
TE_CLOCK        = NORMAL
TE_REF_CLOCK    = 0
TE_HIGHIMPEDANCE        = NO
TE_RX_SLEVEL    = 120
LBO             = 120OH
TE_SIG_MODE     = CCS
FE_TXTRISTATE   = NO
MTU             = 1500
UDPPORT         = 9000
TTL             = 255
IGNORE_FRONT_END = NO
TDMV_SPAN       = 1
TDMV_DCHAN      = 0
TDMV_HW_DTMF    = YES

[w1g1]
HDLC_STREAMING  = YES
ACTIVE_CH       = 16
MTU             = 0
MRU             = 0
DATA_MUX        = NO
TDMV_HWEC       = NO

[w1g2]
ACTIVE_CH       = 1-15.17-31
TDMV_ECHO_OFF   = NO
TDMV_HWEC       = YES
```

# Yate configuration

# Starting and stopping