##Packages
* [All Autocomplete](https://github.com/alienhard/SublimeAllAutocomplete)
* [AutoFileName](https://github.com/BoundInCode/AutoFileName)
* [Babel](https://github.com/babel/babel-sublime)
* [EditorConfig](https://github.com/sindresorhus/editorconfig-sublime)
* [Focus File On Sidebar](https://github.com/miguelgraz/FocusFileOnSidebar)
* [Git](https://github.com/kemayo/sublime-text-git)
* [Sidebar Enhancements](https://github.com/titoBouzout/SideBarEnhancements)
* [Stylus](https://github.com/billymoon/Stylus)
* [Oceanic Next Color Scheme](https://github.com/voronianski/oceanic-next-color-scheme)
* [SoDaReloaded](https://github.com/Miw0/sodareloaded-theme)

##Installation 
Bring up the `Command Palette` -> `Package Control: Install Package` -> type the name.

##How to setup the ESLint for ST3
```
npm install -g eslint
npm install -g babel-eslint
npm install -g eslint-plugin-react
```

In the ST3 `Command Palette`: 
- install `SublimeLinter` and `SublimeLinter-contrib-eslint`
- `SublimeLinter: Choose Lint Mode` -> `Background`

It should look like this:
![ST3 ESLint in actions](http://miksu.cz/d/sublime_eslint.png)

more info [here](https://medium.com/@dan_abramov/lint-like-it-s-2015-6987d44c5b48)

##Recommended Settings
```js
{
	"color_scheme": "Packages/Oceanic Next Color Scheme/Oceanic Next.tmTheme",
	"draw_indent_guides": false,
	"enable_tab_scrolling": false,
	"font_face": "Monaco",
	"font_size": 18,
	"gutter": false,
	"ignored_packages":
	[
		"Vintage"
	],
	"line_numbers": false,
	"margin": 18,
	"rulers": [80],
	"scroll_past_end": true,
	"tab_size": 2,
	"theme": "SoDaReloaded.sublime-theme",
	"translate_tabs_to_spaces": true
}
```

##Tips
* [sublime-text-clipboard-history](http://wesbos.com/sublime-text-clipboard-history)