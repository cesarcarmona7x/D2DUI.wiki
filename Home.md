Welcome to the D2DUI wiki!

This project came out when I was searching a GUI tool for C++ to use in game projects made in Win32 API, which either were not of my liking (DXUT), their code was too big for my project (QT, CEGUI), and/or documentation was too hard to understand (CEGUI, DXUT), so I decided to implement my own. It works with Windows 7 onwards using DirectX 10.1, with C++ 11 stardards.

The project includes the following classes/enums/elements:

D2DHandle:
* class D2DHandle: This class is used for defining and storing all the DirectX graphical objects.

D2DUI: (All these use namespace D2DUI)
* class Border: Defines the properties of a layout's border.
* class RadioGroup: A container to group RadioButton objects. Controls which RadioButton is selected, automatically un-selecting the rest.
* class ToggleGroup: A container to group ToggleButton objects. Controls which ToggleButton is selected, automatically un-selecting the rest.
* enum WINDOW_STATES: It has the following states: NONE (to make std::vector states' size at least 1), ENABLED (neccesary to use WindowBase::setEnabled(bool) for most windows to work), EDITABLE (for TextBox-containing classes only), HOVERED, FOCUSED (for TextBox-containing classes only), PRESSED, CHECKED (for CheckBox only), SELECTED (for grouped windows like RadioButton, ToggleButton, and ListItem<T>), VISIBLE (for all windows).
* class HorizontalConstants: Contains const-static integer values LEFT, CENTER_HORIZONTAL, and LEFT for horizontal text aligning.
* class VerticalConstants: Contains const-static integer values TOP, CENTER_VERTICAL, and BOTTOM for vertical text aligning.
* class newifstream: A ListItem\<T\> member to store file info.
* class ListItem\<T\>: An element for use in ListBase derived objects. Can use ENABLED, HOVERED, PRESSED, and SELECTED states. This code implements wchar_t* and newifstream as values of T.
* class WindowBase: The base class for creating child windows. Its drawing can be updated by using a vector of WINDOW_STATES. Its derived windows use png images to display most elements, which must be stored in "Images\\UI\\[filename.png]".
  * class DialogueBox: public WindowBase: Creates a graphic that displays the scene text. Can have a decoration image, and can be updated character by character.
  * class ScrollBar: public WindowBase: Creates a scroll bar, which can be horizontal or vertical. Can only be HOVERED.
  * class TextLabel: public WindowBase: Creates a static text. Doesn't have any state. By now, its caret measuring only works with fixed-width fonts.
  * class TextBox: public WindowBase: Creates a text box for typing. States can be ENABLED, EDITABLE, and FOCUSED.
  * class Button: public WindowBase: Creates a clickable button. States can be ENABLED, HOVERED, and PRESSED.
    * class ArrowButton: public Button: Creates a button to use in Spinner and ComboBox objects.
  * class CheckBox: public WindowBase: Creates a check box with text. States can be ENABLED, HOVERED, PRESSED, and CHECKED.
  * class RadioButton: public WindowBase: Creates a radio button with text. Must be added to a RadioGroup to work, as its selection depends on the other buttons in such group. States can be ENABLED, HOVERED, PRESSED, and SELECTED.
  * class ToggleButton: public WindowBase: Creates a standard button. Must be added to a ToggleGroup to work, as its selection depends on the other buttons in such group. States can be ENABLED, HOVERED, PRESSED, and SELECTED.
  * class ImageView: public WindowBase: Creates a static image. Doesn't have any state.
  * class ImageButton: public WindowBase: Creates a clickable image, which will be replaced on state changes. States can be ENABLED, HOVERED, and PRESSED.
  * class Spinner: public WindowBase: Creates a number selector, with an editable TextBox and 2 ArrowButton objects. Does not have states by itself, but its components do.
  * class Slider: public WindowBase: Create an option selector that can be dragged or clicked. 
* class ListBase\<T\>: The base class for creating list-based windows.
  * class ComboBox\<T\>: public ListBase\<T\>, public WindowBase: Creates a small list with a TextBox, ScrollBar objects, and a dropdown list controlled by an ArrowButton. Does not have states by itself, but its components do.
  * class ListBox\<T\>: public ListBase\<T\>, public WindowBase: Creates a bigger scrollable list. Does not have states by itself, but its components do.
* enum MSGBoxButtons: Used to create a MsgBox; its values are MSGBOX_OK, MSGBOX_OKCANCEL, MSGBOX_YESNO, and MSGBOX_YESNOCANCEL.
* enum MSGBoxIcon: Used to create a MsgBox; its values are MSGBOX_INFORMATION, MSGBOX_ERROR, MSGBOX_QUESTION, and MSGBOX_WARNING.
* class DialogBase: The base class for creating dialog windows.
  * class MsgBox: public WindowBase, public DialogBase: Creates a modal message box. Does not have states by itself, but its components do.
  * class InfoBox: public WindowBase, public DialogBase: Creates a dialog-like window that only shows information.
  * class PopupNotification: public WindowBase, public DialogBase: Creates a text that appears on top of the screen when a system event happens.
* class LayoutBase: The base class for creating layouts. Can contain both windows and layouts.
  * class LinearLayout: public LayoutBase: Orders windows and layouts one after another, be it horizontally or vertically.
  * class GridLayout: public LayoutBase: Fits windows and layouts in an even-sized table by row and column.
  * class TableLayout: public LayoutBase: Orders TableRow objects vertically.
  * class TableRow: public LayoutBase: Orders windows and layouts horizontally, and takes the height of the largest element.
* class SlotBase: The base class for adding slot features to windows.
  * class SaveSlot: Slot for saving data (TBI).
  * class LoadSlot: Slot for loading data (TBI).

The following classes/elements/features will be implemented in a future:

* class SaveSlot/LoadSlot: public SlotBase: A slot for saving/loading data. It will be designed to be used in layouts. It can include a screenshot of the game, a header including the save number, the date of saving (also in-game date), the in-game location where you last saved (stage number, city, etc.), and a description for the saved game.
* class GifView: public ImageView: A ImageView derivated object for showing gifs. Includes a looping mode. **✔**
* class TabLayout: public LayoutBase: A layout that contains windows and layouts in different tabs.
* class TabContent: public LayoutBase: A layout used inside a TabLayout.
* void recreateResources(std::shared_ptr\<D2DHandle\>& d2d): A method to be called every time you change your application settings, so it recreates the Direct2D items at that time instead of every single frame (it used a lot of CPU).
* std::function<void(std::shared_ptr\<D2DHandle\>&)\> customDraw: A custom method for the user to implement, in case of wanting a special drawing for an individual object.
* Correct the scaling to fit the screen's height/width in full screen according to the aspect ratio of the screen (4:3 and 16:9 only). It has nothing to do with the removed resize method.
* Auto-activating event listeners (for now, you'll have to implement your own).
* A layer system to draw the items on the correct position (so you don't have to call draw and drawDropdown in the update function, for example, instead having the library handle it automatically).
* Making ComboBox\<T\>'s TextBox to autocomplete.
* Making newifstream more detailed.
* Ordering the WindowBase's protected functions to reduce file size, as well as the inherited variables. **✔**

This project does/will not include:

* class GameSettings: Besides from 'bool fullscreen', 'bool aspect43', 'int screenwidth', 'int screenheight', 'int winwidth', and 'int winheight', the rest of the settings are game-dependent.
* OpenGL version (The idea was to make a PlayStation port, but then I discovered it uses a proprietary graphics API instead of OpenGL). I also don't have a developer's license yet.