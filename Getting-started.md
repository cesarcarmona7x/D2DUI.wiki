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