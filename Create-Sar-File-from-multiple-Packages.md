Insert this script into your Squeak workspace:

```smalltalk
|packages sarName preamble|


sarName := 'SGI-Release-X.X'.
packages := 'SWT16-Project11-Tests SWT16-Project11-Core BaselineOfSWT16Project11 SmalltalkCI-Core SmalltalkCI-Squeak-Core STON-Core'.
folder := 'Smalltalk-CI-GUI'.
preamble := String new.
zip := ZipArchive new.
mczStream := RWBinaryOrTextStream on: (String new: 10000).

preamble := preamble,  '(self membersMatching: ''' , folder , ''' , FileDirectory slash , ''*.*'') do: [ :f | self
    extractMember: f].'.

packages substrings do: [ :package | 
    workingCopy := MCWorkingCopy forPackage: (MCPackage new name: package).
    version := workingCopy newVersion.
    version fileOutOn: mczStream.
    (zip addString: mczStream contents as: package , '.mcz') desiredCompressionLevel: 0.
    preamble := preamble, String cr, 'self fileInMonticelloZipVersionNamed:''' , package , '.mcz''.'.
].

zip addString: preamble as: 'install/preamble'.
zip writeToFileNamed: sarName , '.sar'.
```

Modify `packages` and `sarName` as needed, and run the script. Just `Accept` every single popup and wait for the script to finish.

Copy the project directory of your Resources Folder into the root direcotry of the sar archive (which in fact is just a zip archive, so you can use any zip utility).

Congratulations! You will now find the .sar file in the `Resources` folder of your Squeak image.