### Siple way:  
1. Move all `📄.vtf` files from `materials\vgui\creators` to `materials\vgui\replay\thumbnails\creators`  
2. Open 📄`resource\ui\mainmenuoverride.res` nad replace all  
`"image" "creators/IMAGE NAME"` to `"image" "replay/thumbnails/creators/IMAGE NAME"`  
*Or just simply replace `"creators/` → `"replay/thumbnails/creators/`*

### More coding way:  
📁resource/ui
📄mainmenuoverride.res
Replace every:
```"SubImage"
{
	"ControlName"	"ImagePanel"
	"fieldName"		"SubImage"
	"xpos"			"cs-0.5"
	"ypos"			"cs-0.5"
	"zpos"			"1"
	"wide"			"64"
	"tall"			"8"
	"visible"		"1"
	"enabled"		"1"
	"scaleImage"	"1"
	"image"			"creators/IMAGE NAME"
	
	"proportionaltoparent"	"1"
	"mouseinputenabled"	"0"
	"keyboardinputenabled" "0"
}
```  
With:  
```
	"font"			"aregular12"
	"textAlignment"		"left"
	"default"		"1"
```

📁resource  
📄gamemenu.res  
Remove everything starting from `"Ccreatorlabel"` and replace it with this:
```
	"Ccreatorlabel"
	{
		"label"			"CREATORS.TF"
		"command"		"engine cl_disablehtmlmotd 0; say_team !s; cancelselect"
		"tooltip"		""
		"OnlyInGame"	"1"
	}
	"CCampaign"
	{
		"label"			"D"
		"command"		"engine cl_disablehtmlmotd 0; say_team !ca; cancelselect"
		"tooltip"		""
		"OnlyInGame"	"1"
	}
	"CContracker"
	{
		"label"			"E"
		"command"		"engine cl_disablehtmlmotd 0; say_team !c; cancelselect"
		"tooltip"		""
		"OnlyInGame"	"1"
	}
	"Cprogress"
	{
		"label"			"F"
		"command"		"engine cl_disablehtmlmotd 0; say_team !contract; cancelselect"
		"tooltip"		""
		"OnlyInGame"	"1"
	}
	"CStore"
	{
		"label"			"B"
		"command"		"engine cl_disablehtmlmotd 0; say_team !store; cancelselect"
		"tooltip"		""
		"OnlyInGame"	"1"
	}
	"Cloadout"
	{
		"label"			"C"
		"command"		"engine cl_disablehtmlmotd 0; say_team !l; cancelselect"
		"tooltip"		""
		"OnlyInGame"	"1"
	}
	"Citems"
	{
		"label"			"A"
		"command"		"engine cl_disablehtmlmotd 0; say_team !i; cancelselect"
		"tooltip"		""
		"OnlyInGame"	"1"
	}
}
```