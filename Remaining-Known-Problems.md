- It's just cutting off param names that have a number in front, incorrectly assuming they're all like "6 whatevername", but even ones that are like name="75%"
- It needs to check for existing arg names, it's adding arg4 twice for example here or other places:

	`setWorkArea(workAreaType: any, arg2: any, arg3: any, arg4: any, arg4: number, startTime: number, endTime: number): boolean;`
- It's not combining types correctly:
	 * `@param outputPath If outputPath is empty`
	* `@param arg2 then the output file location will be generated based on the source location.`
- It's dumbly checking for the string "optional" and marking it as optional even if the parameter itself isn't, like "Optionally pass in an Object"