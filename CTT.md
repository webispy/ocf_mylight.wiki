## Terminology
- CTT: Conformance Test Tool
- IUT: Implementation Under Test
- PICS: Protocol Implementation Conformance Statement

## Install
- WinPcap (>4.1.0.2001) required. (https://www.winpcap.org/install/default.htm)

## Usage
### Select DUT
- File -> Select DUT -> Check the device in the 'Devices' panel -> Next
- -> Choose PICS configuration file -> Next
- -> Select Testing Profiles (default 'OCF Server') -> Next

### Test Run
- Run selected test cases: Press '>' button on the toolbar
- Run only one specific case: Double-Click the item

### Result view
- Options -> Result Viewer

## Modify CTT
- CTT is located "C:\Program Files (x86)\OCF Certification Test Tool" path.
- You can modify the test cases through editing Python scripts
- You should open the editor program(e.g. notepad) with Administrator mode

### Disable secure mode
- Open "\Configuration\OCF\TestCasesUtils\CT_Configuration.py"
- Change Line 20: "_secured = True" to "_secured = False"

### Detailed analysis of test cases
- You can find all the test cases in the "\Configuration\OCF\TestCases" directory.

## Tips
- If you want to debug packet dump, please install the Wireshark program. And enable the network trace option in CTT(Options -> Network Trace -> Enable network traces)

## Bugs
### 1.5
### 1.4.0.0
- oic.wk.mnt required interfaces: ['oic.if.baseline', 'oic.if.r'] error report.
  - In the OIC Core Spec v1.1.2, 'oic.if.rw' is correct.
