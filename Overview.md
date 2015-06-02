# Introduction #

Special Measure provides a simple frontend for MATLAB's instrument control toolbox, allowing users to quickly set up flexible scans through parameter space.



---

# Quick Reference #
## Structures ##
  * [Scans](Scans)
  * [smdata](smdata)

## Functions ##
### Main measurement routine ###
| **[smrun](smrun)** | Run a scan. |
|:----------------------|:------------|

### Channel Control ###
| | |
|:----------------------|:----------------------|
| **[smset](smset)** |   Set channel values. |
| **[smget](smget)** |  Read channel values. |
| **[smprintchannels](smprintchannels)** | Print channel information |
| **[smprintrange](smprintrange)** |    Print range and rate information |
| **[smprintinst](smprintinst)** |    Print instrument information |

### Scan configuration ###
| | |
|:----------------------|:----------------------|
| **[smdiagpar](smdiagpar)**   | Configure scan rotation. |
| **[smscanpar](smscanpar)**   | Set scan range and resolution. |
| **[smalintrafo](smalintrafo)** | Set up a rotated scan.   |
| **[smprintscan](smprintscan)** | Print scan parameters.   |

### Setup ###
| | |
|:----------------------|:----------------------|
| **[smaddchannel](smaddchannel)** | Create a new channel |
| **[sminitdisp](sminitdisp)**     |   Configure  figure 1001 to display current channel values.  To disable this feature, close figure 1001. |
| **smcheckdata** | Adds empty configch, configfn, chanvals to smdata if they don't exist |

### Instrument Control ###
| | |
|:----------------------|:----------------------|
| **[smopen](smopen)**  |   Open instruments. |
| **[smclose](smclose)** | Close instruments.  |
| **[smprintinst](smprintinst)** |	 Print instrument information |

### Low-level Instrument I/O ###
| | |
|:----------------------|:----------------------|
| **[smprintf](smprintf)** | Wrapper for fprintf. |
| **[smscanf](smscanf)**   | Wrapper for fscanf.  |
| **[smquery](smquery)**   |  Wrapper for query.  |

### Lookup Functions ###
|    |      | 
|:---------------- | :-------------- |
| **[sminstlookup](sminstlookup)** | Converts str or cell array of instrument names to vertical list of smdata indices |  
| **[smchanlookup](smchanlookup)** | Converts str or cell array of channel names to vertical list of smdata indices | 
| **[smchaninst](smchaninst)** | Gets the instrument and channel index for list of channels | 


### Logging ###
|    |      | 
|:---------------- | :-------------- |
| **logadd** | Add line to logfile |  
| **logentry** | Add line to logfile with date | 
| **logsetfile** | Change logfile | 

---

## Auxiliary functions ##
### Configuration and control of specific instruments ###

| **smarampYokoSR830dmm** | Set up linewise acquisition with dmm and/or lockin |
|:------------------------|:---------------------------------------------------|
| **smarampYokoSR830**    |    Subset of above, no dmm support                 |
| **smarampYokoTDS**      |      Set up linewise acquisition with TDS5104.     |
| **smaDMMsnglmode**      |	     Restore default sample parameters for DMM(s). |
| **smastopYokos**        |	     Stop ramps on Yokos.                          |

### Trigger routines (used as trigfn's) ###
| **smatrigYokoSR830dmm** | |
|:------------------------|:|
| **smatrigYokoTDS**      | |
| **smatrigYokoSR830**    | (Obsolete, no longer maintained) |
| **smatrig**             | |


---

### Other routines, mainly used internally ###
| **smdispchan**   | Update display of current values |
|:-----------------|:---------------------------------|
| **smchanlookup** | Translation from channel name to index |
| **sminstlookup** | Translation form device name to index |
| **smchaninst**   | get instrument associated with a channel |