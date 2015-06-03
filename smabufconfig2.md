`smabufconfig2(scan, cntrl, getrng, setrng, loop}`
 
\item  \texttt{cntrl}: 'fast', 'arm', 'trig'
 \item \texttt{getrng}: The index of the \texttt{getchan}(s) in \texttt{loop}
 
\item \texttt{setrng}: Arguments for the readout driver that will configure readout. Typically \texttt{npoints} and \texttt{rate}. 
 \item \texttt{loop}: Loop containing the \texttt{getchan} whose readout we are configuring. 

\end{description*}

This is not pseduocode: it first discusses how smabufconfig is used in running pulsed scans, and then briefly discusses it with respect to buffered readout in charge scans, both DAQ and Lock-In based. 

 \begin{itemize}
 \item If this uses the 'fast' \texttt{cntrl}, the buffered readout \texttt{getchan} is in the first loop, and data comes from, e.g. many pulses running for each point in the first loop. Otherwise, the \texttt{getchan} is in the 2nd (or greater) loop, and comes from SM sweeping through a line of data. In each case, \func{smabufconfig2} may reconfigure the number of points and \texttt{ramptime} in the scan so that the rate is a multiple of the sampling rate of the readout instrument, and the \texttt{setrng}(s) fulfill all other weird instrumental requirements.  
  \item When \func{smabufconfig2} is used with the DAQ for pulsing, the arguments used are: \texttt{ctrl}: 'fast arm', \texttt{getrng}: 1, and \texttt{setrng}: [npulse 1/pulselength]. 
  \item If a 'fast' is a \texttt{cntrl} and there's no loop given, sets the loop to 1.
 \item Sets \texttt{getic} to be all the \texttt{getchans} in \texttt{loop} of the passed scan. In this case, these are DAQ channels and Time.
 \item Since \func{getrng} is passed and is 1, the getchan is now set to be the first of the getchans, i.e. the DAQ channel. 
 \item Because 'fast' is a \texttt{ctrl}, loops through the getchans, in this case just the first DAQ fn, and calls it with option 5 and [npulse 1/pulselength].
 \item If 'arm' is a \texttt{ctrl}, sets the first scan \func{prefn} to call the smatrigfn with operation 4. In the scan, smatrigfn will then call the DAQ driver. 
 \item If not using fast, loop is set to 2, and setic is set to the setchans of the first loop in the scan. If setrng is given, we now select only the setchan with index setrng. We then gather the getchans from the loop 2, and select the one given by getrng if its given. Next, loop through the getchans, calling their driver with the arguments scan.loops(1).npoints, 1/abs(scan.loops(1).ramptime) and the setrng. Note: it seems like only very strange cases would have this work, given that it also defines which setchan we are using. 
 \item If 'trig' is a \texttt{cntrl}, sets the trigfn to be \func{smatrigfn}, with the arguments of setic, getic. 
 \item A charge scan would have options ('arm', 1, [scan.loops(1).npoints 1/scan.loops(1).ramptime]). Thus in this case, the buffered readout occurs in the second loop. Here, \texttt{npoints} and \texttt{ramptime} will be redefined if need be. 
 \item Bonus: The buffered readout done by the lock-in is even simpler. It is set up with arguments 'trig', 1, [scan.loops(1).npoints,  1/scan.loops(1).ramptime]. This calls the driver with option 5 to configure the scan, then sets \func{smatrigfn} as a \func{trigfn} in the 1st loop with getchan and setchan instchans.  
 \item Example with Pulses:  
 
  The DAQ is configured in \func{smabufconfig2} with a 'rate' of the inverse pulse length, and with \texttt{npoints} = \texttt{nloop} * \texttt{npulse}. \texttt{downsamp} gives the number of points collected by the DAQ in one pulse. For instance, with \texttt{samprate} = 50 MHz and pulse length = 4 us, \texttt{downsamp}=200 = length(mask), which is true for something like 172:193. For \texttt{nloop} = 100 and \texttt{npulse} = 75, npts = 100 * 75 * 200 = 1,500,000, which will take up 2 buffers. 
    
   As the data is gathered, it is reshaped to have size \texttt{downsamp} x \texttt{nsamp}, where \texttt{nsamp} is the number of samples per record (see description of DAQ driver above for more information). Points with indices (172:193,:) are gathered and averaged, so that we end up with 100 * 75 = 7500 points. 
 
 \end{itemize}