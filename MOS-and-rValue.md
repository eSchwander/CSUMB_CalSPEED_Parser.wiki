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
