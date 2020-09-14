--This page is incomplete--
The following page will show the minimum code you need to call from each component in order to make it work properly. Most classes require using pointers; I suggest using smart pointers in order to save lines spent on calling delete.

TextLabel (we will be using a variable called std::shared_ptr\<TextLabel\> label):

`//In the D2DUI.cpp file, I use the default shared_ptr constructor because make_shared isn't allowed in VS2012`

`label=std::make_shared<TextLabel>(L"Hello world");`

`//This will create a padding of (0,0,0,0);`

`label->setPadding(0,0);`

`//This will align your label to the left of the bounds' rect`

`label->setHorizontalTextAlignment(HorizontalConstants::LEFT);`

`//This will align your label to the center vertically from the bounds' rect`

`label->setVerticalTextAlignment(VerticalConstants::CENTER_VERTICAL);`

`//This will initialize the opacity to 1.0f`

`label->setOpacity();`

`//This will set the locale to en-us`

`label->setLocale(L"en-us");`

`/*`
`This will resize your label to 100x30 pixels with a rect of (10,10,110,40). This will only be reflected the next time you call recreateResources.`
`Alternatively, you can use the setSize(100,30) if your label is nested within a LayoutBase object.`
`*/`

`label->setBounds(10,10,110,40);`

`//This is necessary if the label is nested within a layout or is a standalone component.`

`label->setVisible(true);`

`//This will set the text size to 12 pixels`

`label->setTextSize(12.f);`

`//This will set the font to Microsoft Sans Serif`

`label->setFont(L"Microsoft Sans Serif");`

`//This will set the font color to 0.f,0.f,0.f,1.f (black)`

`label->setForeground(0.f,0.f,0.f);`

TextBox (we will be using a variable called std::shared_ptr\<TextBox\> tb):

`//In the D2DUI.cpp file, I use the default shared_ptr constructor because make_shared isn't allowed in VS2012`

`tb=std::make_shared<TextBox>();`

`tb->setEnabled(true);`

`//You can set this to false if you want the TextBox to be read-only`
`tb->setEditable(true);`

`tb->setPadding(0,0);`

`tb->setHorizontalTextAlignment(HorizontalConstants::LEFT);`

`tb->setVerticalTextAlignment(VerticalConstants::CENTER_VERTICAL);`

`tb->setOpacity();`

`tb->setLocale(L"en-us");`

`tb->setBounds(10,10,160,40);`

`tb->setVisible(true);`

`tb->setTextSize(12.f);`

`tb->setFont(L"MS Gothic");`

`tb->setForeground(0.f,0.f,0.f);`

Button (we will be using a variable called std::shared_ptr\<Button\> btn):

`//In the D2DUI.cpp file, I use the default shared_ptr constructor because make_shared isn't allowed on VS2012`

`btn=std::make_shared<Button>(L"Hello world");`

`btn->setEnabled(true);`

`//This will create a padding of (0,0,0,0)`

`btn->setPadding(0,0);`

`//This will align your button to the center horizontally from the bounds' rect`

`btn->setHorizontalTextAlignment(HorizontalConstants::CENTER_HORIZONTAL);`

`//This will align your button to the center vertically from the bounds' rect`

`btn->setVerticalTextAlignment(VerticalConstants::CENTER_VERTICAL);`

`//This will initialize the opacity to 1.0f`

`btn->setOpacity();`

`//This will set the locale to en-us`

`btn->setLocale(L"en-us");`

`/*`
`This will resize your button to 150x30 pixels with a rect of (10,10,160,40). This will only be reflected the next time you call recreateResources`
`Alternatively, you can use the setSize(150,30) if your button is nested within a LayoutBase object.`
`*/`

`btn->setBounds(10,10,160,40);`

`//This is necessary if the button is nested into a layout or is a standalone component.`

`btn->setVisible(true);`

`//Sets the text size to 12 pixels`

`btn->setTextSize(12.f);`

`//Sets the font to Microsoft Sans Serif`

`btn->setFont(L"Microsoft Sans Serif");`

`//Sets the font color to 0.f,0.f,0.f,1.f (black)`

`btn->setForeground(0.f,0.f,0.f);`

Finally, add the objects to the draw queue and call the recreateResources method from a context where you can access the d2d object.