In your stdafx.h file, include the following files:

`#include <d2d1.h>`

`#include <D2D1Helper.h>`

`#include <DWrite.h>`

`#include <comdef.h>`

`#include <wincodec.h>`

`#include <d3d10.h>`

`#include <d3d10_1.h>`

`#include <d3d11.h>`

`#include "wincodec.h"`

`#include "wrl.h"`

`#include "wrl/client.h"`

`using Microsoft::WRL::ComPtr;`

`using namespace D2D1;`

`#include "D2DUI.h"`

`using namespace D2DUI;`


Add std library headers as needed (I am not quite sure what can be omitted in my file, so I leave it to your choice).


Initialize the windows as required (see the initialization page, coming soon). Then add them to the D2DUISystem class with the following syntax:


`D2DUISystem::getInstance().addDrawToQueue(layer_number,name_object->drawing);`

Note: You only have to add the parent component to the draw queue. Nested windows will be drawn automatically, but if they are on a Layout, they are only drawn if they are visible before getting the recreateResources called.


Finally, call the draw function from D2DUISystem (d2d refers to the item: std::shared_ptr\<D2DHandle\> d2d):


`d2d->target->Clear(ColorF(ColorF::Black));`

`d2d->target->BeginDraw();`

`//Call draws that do not require D2DUISystem or are drawn below it.`

`D2DUISystem::getInstance().draw(d2d);`

`//Call draws that do not require D2DUISystem or are drawn above it.`

`d2d->target->EndDraw();`

`d2d->swapchain->Present(1,0);`

At the end of your application, don't forget to restore the swap chain fullscreen state to false:

`d2d->swapchain->SetFullscreenState(false,NULL);`