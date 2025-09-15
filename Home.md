# **win|RTA** wiki

win|RTA is a true constant percentage bandwidth analyzer.  It is designed to use pink noise as a test signal.  It uses standard C for the computational engine and Tcl/Tk for the interface.  Filtering is done by sixth-order Butterworth filters.  win|RTA also utilizes time averaging, which is essential when measuring pink noise.  

There are many planned an possible developments:

> Concurrent in addition to sequential multiplexing.

> Implement Leq (m).

> Bring the internal FFT used for development into the user space.

> Develop FAR (First Arrival Response).  This is a stimulus-response test that utilizes a test signal composed of fractional octave bursts added to together to cover the entire audio spectrum.  The test signal is sent through the loudspeakers and picked up by the receiving microphone.  The signal is then broken down into its individual bursts to isolate the early arrival response.
> The first iteration has shown to be useful, especially in difficult acoustic spaces.  The code for a second version has been written, but must be incorporated into the program.
> This test has the potential to get data unavailable by gating techniques.

> There are also a number of structural improvements that can be made to the program.
