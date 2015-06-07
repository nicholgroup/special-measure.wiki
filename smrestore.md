**smrestore**(_file_, _channels_, _ramprate_)
 
> Restores channel values to value during previous scan. All Special Measure scans save a list of configch and configvals with the data. The configvals are a list of values of channels at the time of the scan. The configch to save are specified by smdata.configch. 

If _channels_ is not provided, this restores all configch to their previous channel. This can be useful, for instance, if you try tuning a set of voltages on a quantum dot to change its properties and don't like the result, but know a 'good' scan from any prior time that you want to start up at again. 