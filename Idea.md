 고쳐야 할곳 : build_dir/target-mips_34kc_uClibc-0.9.33.2/linux-ar71xx_generic/compat-wireless-2014-05-22/

에 있는  것들

compat/


Arif:

LXR:
http://lxr.free-electrons.com/
tcp_send_ack()
http://lxr.free-electrons.com/source/net/ipv4/tcp_output.c#L3338 

http://www.campsmur.cat/files/mac80211_intro.pdf 

http://lxr.free-electrons.com/source/include/linux/skbuff.h?v=3.13

박달:
Links:

https://github.com/erikarn/ath9k-docs/blob/master/ath9k-xmit.txt

net/mac80211/status.c
에서 ieee80211_frame_acked 라는 함수는 l2 ack 를 받을때 콜된다. 그래서 여기서 l4 ack를 보내게 하면 될 것 같다.
sk_buff 라는 타입은 패킷을 뜻하는 것 같은데, 이것을 살펴봐서 tcp header를 찾고 이것을

김현수:
