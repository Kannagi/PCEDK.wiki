To read the joy pad, just read the variable: `PCEDK_JOYPAD1`  
There is also `pad1h`, and from 1 to 4 

Read `PCEDK_JOYPAD1` : 
- `PCEDK_JOYPAD_A`
- `PCEDK_JOYPAD_B`
- `PCEDK_JOYPAD_START`
- `PCEDK_JOYPAD_SELECT`
- `PCEDK_JOYPAD_UP`
- `PCEDK_JOYPAD_DOWN`
- `PCEDK_JOYPAD_LEFT`
- `PCEDK_JOYPAD_RIGHT`


Example:
```
if PCEDK_JOYPAD1 & PCEDK_JOYPAD_A
{
	// code
}
		
if PCEDK_JOYPAD1 & PCEDK_JOYPAD_B
{
	// code
}	
```