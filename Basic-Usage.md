# Classes

## PSASP (in PyPSASP.PSASPClasses)

### PSASP
    PSASP(path_temp,path_resources)

* path_temp: "Temp" folder of PSASP, where you should arrange your input files for calculation (LF.L* if LF; LF.L*, LF.LP*, ST.S*, DATALIB.DAT if ST).
* path_resources: folder where you should put exe and dll resources (Wmlfmsg.exe, wmudrt.exe, WMLFRTMsg.dll, UDCore.dll, fastdb.dll, lforDLL.DLL by far).

### calculate_LF
    calculate_LF()
Calculate load flow based on data with in folder path_temp.

### calculate_ST
    calculate_ST()
Calculate transient stability based on data with in folder path_temp.

### calculate_SST_LIN
    calculate_SST_LIN()
Small signal stability linearity based on data with in folder path_temp.

### calculate_SST_EIG
    calculate_SST_EIG()
Calculate eigenvalues and eigen vectors of small signal stability based on data with in folder path_temp.

###  calculate_CCT
    calculate_CCT(path_save_left, path_save_right,func_change_t=func_change_t_regular,
                  func_judge_stable=func_judge_stable_regular,
                  Tstep_max=0.2, label=None)

Calculate CCT using dichotomy.

* path_save_{left,right}: folder to save outputs of {left,right} point(s).
* func_change_t: function to change CT, should be formulated as func_change_t(P, t), where P is a PSASP class and t is a float.
* func_judge_stable: function to judge stable, should be formulated as func_judge_stable(P), where P is a PSASP class.
* Tstep_max: tentative step in the early calculation period. 
* label: label to show.

