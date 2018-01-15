# Overview
1. **Theme file structure**
    1. _color section_
    2. _fonts section_
    3. _style section_
2. **Creating your own themes**
3. **Loading a theme**
4. **Altogether**


## File Structure
Theme-files have 3 main entry points. These primary points are `colors`, `fonts`, and `styles`. Colors and Fonts are used for variable reference and styles are where the guts of the theme-system are.

### Color section
Colors are values you store under a global name. Each key inside of the color section will represent a color you can reference anywhere else in your theme/theme-file.

_Example:_
```json
	"colors":{
		"clear": "#181818",
		"windowClearColor":"clear"
	},
```
As you can see, the keys are the name of the color, and the value is a hex string **or** *even* a color you already defined!

### Font section
Fonts are exactly what they are. They're a collection of fonts under a name you will be using throughout your theme! Font's are defined in a string format as `"file-name.ttf,integer"`.

_Example_:
```json
	"fonts":{
		"normal":"DejaVuSans.ttf,16",
		"fixedWidth":"DejaVuSansMono.ttf,16",
		"small":"DejaVuSans.ttf,14"
	},
```
Now you can use the fonts `normal`, `fixedWidth`, or `small` as values for fonts in your styles section.

 
### Styles General
Styles are the primary focus for a theme. Here you will be defining what each style will be displayed as. It is a collection of keys which are later used in your app by their respective classes. All styles derive from the default style by default. . . 

Styles are in charge of the following:
- Defining properties
- Extending from other styles
- States of a style

#### Style Properties 
A brief summary of what each property is supposed to do.
- `backgroundColor`: Background color for an object. A `string` of _hex_ or a _color key_ index.
- `extends`: Defines what style to inherit from. A `string`.
- `font`: Defines what the text inside this style will be using. A `string` referencing a _font key_.
- `iconColor`: Background color for an object. A `string` of _hex_ or a _color key_ index.
- `icons`: This is a texture([example](https://github.com/blitz-research/monkey2/blob/develop/modules/mojox/assets/themes/checkbox_icons.png)) full of other icons.  A `string` _link_ to a _image file_.  
- `margin`: ...
- `padding`: ...
- `skin`: Typically for texturing input, like a button. A `string` _link_ to a _image file_. 
- `skinColor`: Defines the background color for a skin. A `string` of _hex_ or a _color key_ index.
- `textColor`: Defines the color of the font being displayed. A `string` of _hex_ or a _color key_ index.

#### 