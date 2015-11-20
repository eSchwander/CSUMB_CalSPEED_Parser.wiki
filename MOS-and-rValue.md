The following function is use to parse rValue and can be found at PyFiles/FileParser/PING_Test.py:

    def calc_rValMOS(self, delayThreshold=150):
        """
        Calculates the R-Value and MOS score for this connection based on the RTT
         values recorded in the test.
        ARGS:
            delayThreshold      Integer, the threshold millisecond value of the PING RTT
        RETURNS:
            List of two Integers, the R-Value and MOS score of the PING test
        """
        if not self.ContainsErrors:
            #Setting the variables which will hold the float values passed to the
            # original calc_rVal_MOS function
            totalCnt = 0.0
            totalLost = 0.0
            totalTPng = float(len(self.Times))
            totalSum = 0.0
            totalMax = 0.0
            # F(d) -the rate of packets below delay threshold, done by incrementing
            # this value for every packet that is below delayThreshold and then dividing by
            # the total number of measurements. This value is recorded in the variable below
            totalFd = 0.0
            #We will now begin to calculate the values that will be passed to the
            # original calculation function
            totalMax = self.RTTMax if (totalMax < self.RTTMax) else totalMax
            totalLost += self.PacketsLost
            #Now we loop through all of the ping times so that we can add them to the
            # totalSum variable. If the time retrieved is not 0, the value is added
            # to the totalSum variable and totalCnt is incremented. We also increment
            # "Fd" if the time is above the given threshold "delayThreshold"
            for pingPacket in self.Times:
                if pingPacket.RTT > 0:
                    totalCnt += 1
                    totalSum += pingPacket.RTT
                    if (pingPacket.RTT < delayThreshold):
                        totalFd+=1
                    #END IF
                #END IF
            #END FOR
            #Returning (rVal, MOS)
            if totalCnt != 0:
                return calc_rVal_MOS(totalSum, totalCnt, totalTPng, totalLost, totalFd)
            else:
                return [0.0,1.0]
        else:
            return [self.ErrorType]*2
    #END DEF



This next function is used to calculate MOS and can be found at PyFiles/FileParser/_parserUtils/basic_utils.py:


	def calc_rVal_MOS(pktSum, pktCount, pktExpected, pktLost, pktFd):
		"""
		This takes a few given numbers that come from determining RTT and packet loss,
		and returns the rVal and MOS as a tuple.
		ARGS:
			pktSum          Float, sum of RTT values of all pings in a Ping test
			pktCount        Float, number of pings in Ping test that did not fail
			pktExpected     Float, number of successful pings expected
			pktLost         Float, number of unsuccessful pings in a Ping test
			pktFd           Float, number of pings whose RTT was less than a given limit (150 ms)
		RETURNS:
			(rVal, MOS)     Tuple of Floats
		"""
		#Doing some value checking
		for elem in [pktSum, pktCount, pktExpected, pktLost, pktFd]:
			if not isinstance(elem, float):
				raise TypeError
		#END FOR
		#Calculating the average RTT (Sum is a sum of all RTT, Count is how many)
		pktAverage = pktSum / pktCount

		#pktFd is the number of packets (i.e. pings) where the RTT was below
		# a certain threshold. We divide that by how many pings were sent (pktExpected)
		# to get a decimal representation of the ratio.
		pktFd = pktFd / pktExpected

		#Loss rate is calculate using this formula
		P_n = pktLost / pktCount
		#Loss rate of jitter buffer is calculated using this formula
		P_b = (1 - P_n) * (1 - pktFd)
		#Equipment Impairment Factor
		I_eEff = 5 + (90 * (P_n+P_b) / (P_n+P_b+10) )
		#Calculating H(x). This is either 0 or 1
		H_of_X = 0 if ((pktAverage-177.3) < 0) else 1
		#Calculating Delay Impairment Factor
		I_d = (0.024 * pktAverage) + (0.11 * (pktAverage-177.3) * H_of_X)

		#Now we can finally calculate the rValue and the MOS
		rValue = 93.2 - I_d - I_eEff
		MOS = 1 if (rValue <= 0) else ( 1 + (0.035*rValue) + (rValue * (rValue-60) * (100-rValue) * 7 * 0.000001 ) )
		#This line is for rounding off the extra numbers on the end of the MOS value.
		# We just want 1 place after the decimal
		MOS = float(round(MOS*10))/10.0
		#And now we return a tuple of the rVal and MOS value. Returned in a tuple
		# because I didn't want to use an array. Deal with it
		return [rValue, MOS]
	#END DEF

---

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
    
The same line can also be used to fine the number of successful pings:
        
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
    
So there you go we now have the MOS value from our west ping test. This MOS is represented wMOS in the csv, which you can see is 4.2. Do this again with the east ping test and we get eMOS.
