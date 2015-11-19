### Localize Behaviors to a new language

1. Install [VS Extension Multilingual App Toolkit] (https://visualstudiogallery.msdn.microsoft.com/5e2a913c-709c-44e6-8b90-a552eede1903) (MAT).
	- This will allow you to add and edit .xlf files
2.	For Managed and Native solutions, Interactions and Interactive projects
	- `Project > Multilingual App Toolkit > Add translation language`
	- Pick the language you want. This will create a .xlf file inside the MultilingualResources folder and an empty .resw inside Resources folder
3.	Open the .xlf file (MAT editor will pop-up) and translate the strings
4.	Save everything and build.
5.	.resw will be ready to go after build completes


For more information, refer to [this commit] (https://github.com/Microsoft/XamlBehaviors/commit/1c626ae6d2313c71e7fcf815f253655b687f4a22) for all the steps and files that need to be added and modified for each language. 