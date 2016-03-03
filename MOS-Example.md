The following is an example of how we can calculate MOS using the result of an iperf ping test:

    Starting Test 2: Ping West....
    
    PING 54.241.14.161 (54.241.14.161) 56(84) bytes of data. 
    64 bytes from 54.241.14.161: icmp_seq=1 ttl=42 time=46.7 ms 
    64 bytes from 54.241.14.161: icmp_seq=2 ttl=42 time=93.0 ms 
    64 bytes from 54.241.14.161: icmp_seq=3 ttl=42 time=100 ms 
    64 bytes from 54.241.14.161: icmp_seq=4 ttl=42 time=49.8 ms 
    64 bytes from 54.241.14.161: icmp_seq=5 ttl=42 time=52.7 ms 
    64 bytes from 54.241.14.161: icmp_seq=6 ttl=42 time=111 ms 
    64 bytes from 54.241.14.161: icmp_seq=7 ttl=42 time=93.5 ms 
    64 bytes from 54.241.14.161: icmp_seq=8 ttl=42 time=92.1 ms 
    64 bytes from 54.241.14.161: icmp_seq=9 ttl=42 time=90.6 ms 
    64 bytes from 54.241.14.161: icmp_seq=10 ttl=42 time=92.7 ms 
    
    --- 54.241.14.161 ping statistics --- 
    10 packets transmitted, 10 received, 0% packet loss, time 9014ms 
    rtt min/avg/max/mdev = 46.784/82.345/111.633/22.128 ms 
 
The values you need from the ping test are the packet average, the number of failed and successful pings, the total number of pings, and the number of pings with a round trip time under a certain threshold.
 
 
Packet Average can be found in the final line of the ping statistics, which is at the end of a ping test. This is the line I am talking about:
    
    rtt min/avg/max/mdev = 46.784/82.345/111.633/22.128 ms
    
The total number of pings so far has always been 10. You can see this total in the line above the one previously mentioned:
    
    10 packets transmitted, 10 received, 0% packet loss, time 9014ms
    
The same line can also be used to find the number of successful pings:
        
    10 packets transmitted, 10 received, 0% packet loss, time 9014ms
    
You can find the number of failed pings by finding the difference between the packets received and packets transmitted. That number is of course 0 in this case.
 
 
The final value you need to find is the number of pings with a round trip time below a certain threshold. The threshold we use is 150.
    
    PING 54.241.14.161 (54.241.14.161) 56(84) bytes of data.
    64 bytes from 54.241.14.161: icmp_seq=1 ttl=42 time=*46.7* ms
    64 bytes from 54.241.14.161: icmp_seq=2 ttl=42 time=93.0 ms
    64 bytes from 54.241.14.161: icmp_seq=3 ttl=42 time=100 ms
    64 bytes from 54.241.14.161: icmp_seq=4 ttl=42 time=49.8 ms
    64 bytes from 54.241.14.161: icmp_seq=5 ttl=42 time=52.7 ms
    64 bytes from 54.241.14.161: icmp_seq=6 ttl=42 time=111 ms
    64 bytes from 54.241.14.161: icmp_seq=7 ttl=42 time=93.5 ms
    64 bytes from 54.241.14.161: icmp_seq=8 ttl=42 time=92.1 ms
    64 bytes from 54.241.14.161: icmp_seq=9 ttl=42 time=90.6 ms
    64 bytes from 54.241.14.161: icmp_seq=10 ttl=42 time=92.7 ms
    
As you can see all of the RTTs are below 150 so this value will be 10.
 
Now that we have all these values we can start calculating rValue. The formula for rValue is:
    
    rValue = 93.2 - I_d - I_eEff
     
Now we need to calculate these other values (I_d and I_eEff). The formula for I_d is:
    
    I_d = (0.024 * pktAverage) + (0.11 * (pktAverage-177.3) * H_of_X)
    pktAverage is the average round trip time of all the pings in a test. Our packet average is 82.345.
    So now we have
    I_d = (0.024 * 82.345) + (0.11 * (82.345-177.3) * H_of_X)
    I_d = 1.97628 + (-10.44505 * H_of_X)
     
Now we need to find H_of_X:
    
    H_of_X = 0 if the packet average is under 177.3
    H_of_X = 1 if the packet average is over 177.3
    In our case H_of_X = 0
     
Now using H_of_X we can finish our calculation of I_d:
    
    I_d = 1.97628 + (-10.44505 * 0)
    I_d = 1.97628
    
To finish calculating rValue we now need to find I_eEff:.
    
    I_eEff = 5 + (90 * (P_n+P_b) / (P_n+P_b+10) )
    
As you can see we now need P_n and P_b:
    
    P_n = packets lost / successful pings
    In our case no packets were lost and we have 10 successful pings so
    P_n = 0 / 10
    P_n = 0
    
Next we will find P_b:
    
    P_b = ( ( 1 - P_n ) * ( 1 -  pktFd ) )
    Now we need to find pktFd.
    pktFd = number of packets below a threshold ( we found this to be 10 earlier ) divided by the number of packets sent ( 10 in our case ).
    pktFd = 10 / 10
    pktFd = 1
    With this we can now find P_b
    P_b = ( ( 1 - 0 ) * ( 1 -  1 ) )
    P_b = 0
    
Now we can finish calculating I_eEff:
    
    I_eEff = 5 + (90 * (0+0) / (0+0+10) )
    I_eEff = 5
    
We can finally find our rValue:
    
    rValue = 93.2 - 1.97628 - 5
    rValue = 86.22372
    
Using rValue we can now finally calculate MOS. First of all, MOS = 0 if the rValue was lower than 0. If rValue is greater than 0, we need to follow the following folmula:
     
    MOS = 1 + (0.035*rValue) + (rValue * (rValue-60) * (100-rValue) * 7 * 0.000001 )
    Let's plug in our rValue
    MOS = 1 + (0.035*86.22372) + (86.22372* (86.22372-60) * (100-86.22372) * 7 * 0.000001 )
    MOS = 4.235877672160755840064
    We round this to 1 decimal and get the following
    MOS = 4.2
    
So there you go we now have the MOS value from our west ping test. This MOS is represented wMOS in a csv, which is 4.2.
