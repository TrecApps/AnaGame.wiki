# Prelude

This page is a long one, but if you don't plan of working with 3D support in Anagame, it can be safely skipped.  

This Page assumes prior knowledge of Direct3D (including initialization, shaders, Input layout and constant buffers, etc.)  

It is intended for developers who wish to write more advanced shaders for Anagame, adding support for features such as:  

* Lighting
* Fog
* Liquids
* Textures
* Blending
* Tessellation
* etc.

While I don't anticipate these features needed substantial changes to the Engine Anagame provides, it remains a possibility. This page describes how shader programs work in Anagame. This knowledge should make it easier to extend their capabilities (if necessary).  

# Intro to Anagame Shaders

In the context of AnaGame, there are two major types of shaders: AnaGame shaders and External shaders. AnaGame Shaders are held by the _TWindowEngine_. External Shaders (if Provided) are held by the instance of the _TArenaEngine_. Both of these classes are capable of holding shaders because they both extend the _TShaderHost_ class.  

Because AnaGame was designed with a wide-variety of shaders in mind, it does not limit vertex input to a specific type (in contrast to most DirectX (and possibly other 3D API) tutorials). Because shaders could have a wide variety of features and layouts, AnaGame needs a mechanism to manage this variety and interact with them correctly.  

It does this by having a struct called _ShaderProgram_. The following pieces of information are held by these structures:  
* The Actual Shaders themselves
    * Vertex (Mandatory by Constraints of DirectX)
    * Compute
    * Hull
    * Domain
    * Geometry
    * Pixel (Mandatory by Constraints of DirectX)
* List of Input Elements
* List of Constant Buffers
    * Shader Phase (such as Vertex, Pixel, etc.)
    * Size
    * GPU Slot
    * Purpose for Buffer
        * Color (Optional)
        * Model (mandatory if GPU calculates MVP)
        * View (mandatory if GPU calculates MVP)
        * Camera (mandatory if GPU calculates MVP)
        * MVP (mandatory if CPU calculates MVP)
* Whether the CPU or GPU calculates the MVP
* Location of the Constant Buffers
    * Model
    * View
    * Camera
    * Color
* Number of Textures

# An Example Shader, the Most basic Anagame shader

In order for Anagame Compatible Shaders to be used, they need to be described in a TML file. The following code snippet is the simplest shader offered by Anagame. To best understand how the process works, we can go through this code and focus on each part.  

    `  
    ->TML
    -|Type:ShaderSource
    -|Version:0.0.1
    -/
    
    -|InputSlot:0
    -|BufferPurpose:Position
    -|BufferWidth:4
    -|BufferSize:3
    ->Buff
    -|PixelFile:sColor.fx
    -|PixelFunction:PS_Main
    -|VertexFile:sColor.fx
    -|VertexFunction:VS_Main
    -|ConstantSize:64
    -|ConstantShaderPhase:Vertex
    -|ConstantSlot:0
    -|ConstantPurpose:Model
    ->Const
    -|ConstantSize:64
    -|ConstantShaderPhase:Vertex
    -|ConstantSlot:1
    -|ConstantPurpose:View
    ->Const
    -|ConstantSize:64
    -|ConstantShaderPhase:Vertex
    -|ConstantSlot:2
    -|ConstantPurpose:Camera
    ->Const
    -|ConstantSize:16
    -|ConstantShaderPhase:Pixel
    -|ConstantSlot:3
    -|ConstantPurpose:Color
    ->Const
    `  

This TML file is unlike other TML files in that the Object lines ('->Const' and '->Buff') come _after_ the attribute lines. The _TShaderParser_ collects data about the object before creating the object. As as result, the Attributes describing the locations of the actual file (relative to the TML file's location), can be placed anywhere after the header object.  

    `  
    -|PixelFile:sColor.fx
    -|PixelFunction:PS_Main
    -|VertexFile:sColor.fx
    -|VertexFunction:VS_Main
    `  

These lines tell Anagame the location of the actual shaders themselves (relative to the TML file's location) and the names of the shader functions to pass into DirectX.  

## Vertex Input (**->Buff**)

The Vertex shader is the shader that runs first and it’s job is to perform calculations on the vertices one at a time. The verticies can include an actual 3D vertex, 4D Vertex (where the fourth number should just be 1, a texture coordinate (coordinate on a given image), or some color.  

    `
    -|InputSlot:0
    -|BufferPurpose:Position
    -|BufferWidth:4
    -|BufferSize:3
    ->Buff
    `

This is where the vertex input “buff” “object” comes in regarding the TML file. We see that there are four attributes associated with the buff object: _InputSlot_, _BufferPurpose_, _BufferWidth_, and _BufferSize_.  

* InputSlot: “Channel” to send verticies through, safe to stick with 0
* BufferPurpose: What does this section of the vertex represent? Possibilities include Position, Color, Normal, Texture, amongst others.
* BufferWidth: the number of bytes per variable in the Vertex Buffer
* BufferSize: the number of variables in the section of the buffer

![Image of Vertex](https://github.com/TrecApps/AnaGame/blob/master/Documentation/Read_me_images/Vertex%20Show.png)

## Constant Buffers (**-->Const**)

The Vertex Data changes for every vertex sent to the shaders/GPU. But what if there is some data we wish to be constant across multiple vertices. This is where Constant Buffers in the shader and the const “object” come into play in AnaGame.  

There is a required purpose in AnaGame for these constant buffers. That is to represent the Model-View-Camera set-up common in 3D environments. The Model represents the direction and location of a model (set of vertices). The View represents the location/direction of a camera (the matrix of which will be provided by an instance of Anaface's _TArena_ control when it calls the _TArenaEngine's RenderScene_ method). The Camera represents the perception of the camera (also from the _TArena_).  

There are two ways to represent this set up in shaders provided to AnaGame:  
1. an MVP constant buffer (in which case the three matrices in the Model-View-Camera set up are multiplied by the software (C++))
2. three constant buffers marked as Model, View, and Camera – in which case the matrices are multiplied together by the shaders per vertex

### Code Example using 3 Constant Buffers

In this example, the Shader/GPU is expected to perform the MVP calculation.  

    `
    -|ConstantSize:64
    -|ConstantShaderPhase:Vertex
    -|ConstantSlot:0
    -|ConstantPurpose:Model
    ->Const
    -|ConstantSize:64
    -|ConstantShaderPhase:Vertex
    -|ConstantSlot:1
    -|ConstantPurpose:View
    ->Const
    -|ConstantSize:64
    -|ConstantShaderPhase:Vertex
    -|ConstantSlot:2
    -|ConstantPurpose:Camera
    ->Const
    `

### Code Example using the MVP Constant Buffer

In this case, the CPU is expected to perform the Calculation  

    `
    -|ConstantSize:64
    -|ConstantShaderPhase:Vertex
    -|ConstantSlot:0
    -|ConstantPurpose:MVP
    ->Const
    `

### Constant Buffer attributes

In both examples, the following attributes are given:  

* ConstantSize: the number of bytes taken up by the buffer
* ConstantShaderPhase: Which shader uses it? Vertex shader? Pixel/Fragment shader?
* ConstantSlot: Where in the GPU’s memory slots does this go (each constant buffer MUST have it’s own slot  they cannot be shared)
* ConstantPurpose: What does this Cosntant buffer do, used by AnaGame to know which constant buffer to update based off of the information it’s provided during runtime.

## Rules for Setting up A Successful Anagame Shader

### Rules for the Shader's themselves

1. Make sure that your shader program contains both a Vertex and Pixel shader
2. Make sure you have either 1 64-byte constant buffer set to MVP or 3 64-byte constant buffers set to Model, View, and Camera.
3. Use floating-point values for input data.

### Rules for Writing the TML file describing the shader

1. For both the Input layout and Constant Buffer “Objects”, set their attributes before the object itself.
2. Set the Input Layout Buff objects first. When the Engine sets up a basic shader, it expects to have an input layout available to work with.
3. After the Buff objects are set, set the attributes for the Pixel and Vertex shaders next. 
a. AnaGame needs both shaders to work properly.
b. If you set an alternative shader or constant buffer before setting the Pixel/Vertex shaders, AnaGame will reset the ShaderObject and the constant buffer and other shaders will be lost.
4. For each shader phase, Set the File attribute before each Function. The Function attribute is when AnaGame will attempt to compile the shader.
5. Group the shader attributes by shader phase. (if you set the Hull file and then the Compute function, for example, AnaGame will get confused over which phase to use and Direct3D will fail to compile it)

# Structures for Shader Management

Because Anagame uses structures to represent shaders, anyone willing to work on this aspect of the project should have some understanding of how these structures work. That is the purpose of this section.  

## Shader Parser's structures

### BasicShaderDetails

    `
    typedef struct BasicShaderDetails
    {
    	TrecPointer<TString> vertexFile;
    	bool vertexFileSet;
    	TrecPointer<TString> pixelFile;
    	bool pixelFileSet;
    	TrecPointer<TString> vertexFunction;
    	bool vertexFunctionSet;
    	TrecPointer<TString> pixelFunction;
    	bool pixelFunctionSet;
    }BasicShaderDetails;
    `

This structure is used by the parser to track whether the File and Function strings are set for both the Vertex and Pixel shader. These two shaders are the most crucial for 3D rendering and thus AnaGame will not build your shader object until these two shaders are ready.  

### ConstantBufferDescription

    `
    /*
     * struct ConstantBufferDescription
     * Purpose: Provides information regarding a shaders constant buffers
     */
    typedef struct ConstantBufferDescription
    {
        ShaderPhase sp;		// Shader phase the Constant buffer belongs to 
        int bufferSlot;		// the slot in the GPU this buffer is located 
        bool ModelBuffer;	// Whether this buffer is for Model data
        int size;		// Size in bytes of the constant buffer
	unsigned char purpose;	// What this buffer is used for (used by AnaGame)
    } ConstantBufferDescription;
    `  
This is a structure used and set by the Parser to manage information about a shader’s constant buffer. This structure’s attributes are set when an attribute is set and then pushed onto an array once the object is declared (hence why you set the attributes **before** the object itself).  

For _bufferSlot_, make sure this attribute is different for each constant buffer.
_ModelBuffer_ may be a redundant attribute, as the purpose could be used for whether it is a model buffer or something else.  

Purpose is coded according to the following:
1. (“Color”) the buffer is used for a color
2. (“Camera”) The buffer is a 64-byte projection matrix (GPU does MVP calculation)
3. (“MVP”) The buffer is a 64-byte MVP matrix whose contents are calculated and updated from the CPU
4. (“View”) The Buffer is a 64-byte matrix specifying the location and direction of the camera
5. (“Model”) The Buffer is a 64-byte matrix specifying the location and direction of the model being drawn.

## TShaderHost's data

### Input Buffer Description

Technically, this section describes the data layout of a USHORT used in the following method:  

    `
    TDataArray<D3D11_INPUT_ELEMENT_DESC>* getInputDescription(TDataArray<unsigned short>& bufferDesc, int& buffSize);
    `

with the _bufferDesc_ containing the data needed to describe an Input Element. While technically not a structure, i feel that it is important to discuss it here.  

Section: ----- 3 ---- 2 ---- 1 ---- 0    
field: -- 0b | 0000 | 1111 | 0000 | 1111  

#### Section 0

Known as _Input Purpose_ these bits are used to describe the Input field's purpose to DirectX. The following list (starting at 0) details each possible value in this set of bits.  

0. L"COLOR"
1. L"NORMAL"
2. L"TEXTCOORD"
3. L"POSITION"
4. L"BINORMAL"
5. L"BLENDWEIGHT"
6. L"BLENDINDEX"
7. L"POSITIONT"
8. L"TANGENT"
9. L"FOG"
10. L"TESSFACTOR"

Note: I personally am only familiar with the first four (and even Normal, I’m sketchy on). There was even a previous format that only supported the first four values, though this has since been dropped.  

#### Section 1

Data Width: The Size of each field (or cell in the earlier image) in the input section. If using a regular 4 byte integer or float, use 4. For a Double or a Long Long, use 8. The Current maximum is 15 (though most systems won’t need to use more)  

#### Section 2

Input Slot: There are actually only two logical values Direct3D accepts. I recommend keeping it 0 unless you know what you’re doing. I’m actually not sure what the other value will do.  

#### Section 3

Data Count: The number of fields in the section. Typically, this number is usually three or 4. For example, if you are using three floats to represent the X, Y, and Z of a Vertex, this value should be three. If you have an additional W value in your input, this bit section should be 4. Again, the max is 15.  

### ConstantBufferMark

    `
    /*
     * struct ConstantBufferMark
     * Holds a shader's constant buffer as well as a label signaling what that buffer is 
     */
    typedef struct ConstantBufferMark
    {
        unsigned char label;
        TrecComPointer<ID3D11Buffer> buff;
    } ConstantBufferMark;
    `

This structure holds a shader object’s constant buffer as well as a marker signifying what that buffer does.  

The buff attribute is self-explanatory, so the label should be looked at:  

bit: - 7654 | 3 | 210  
--- 0b 1100 | 1 | 100

bit's "210" describe what the constant buffer is used for - the values are available at the end of the _ConstantBufferDescription_ section.  

Bit 3 explains whether the buffer is for the model or not  

Bits 7654 holds the index of the GPU register that points to the buffer  

### ShaderProgram

This is the structure that holds all the information needed to manage an AnaGame compliant shader, holding all the vertex, pixel, etc. shaders a given shader uses. It also holds input layout information in terms of what the Vertex shader expects.  

There is also a list of constant buffers as well as a series of indexes pointing to the proper constant buffer for a given piece of data (which are initially set to -1 until properly assigned).  

    `
    /*
     * struct ShaderProgram
     * Holds all of the resources that constitute a shader as well as indexes to imprtant 
     *	resources within the shader
     */
    typedef struct ShaderProgram
    {
        TrecComPointer<ID3D11VertexShader> vs;
        TrecComPointer<ID3D11ComputeShader> cs;
        TrecComPointer<ID3D11DomainShader> ds;
        TrecComPointer<ID3D11GeometryShader> gs;
        TrecComPointer<ID3D11HullShader> hs;
        TrecComPointer<ID3D11PixelShader> ps;
        D3D11_INPUT_ELEMENT_DESC* elements;
        unsigned char elementCount;
        int bufferSize;
        TrecComPointer<ID3D11InputLayout> layout;
        HRESULT layoutError;
        TDataArray<ConstantBufferMark> constantBuffers;
        signed char cameraLoc;
        signed char colorLoc;
        signed char modelLoc;
        signed char viewLoc;
        signed char TextureCount;
        bool mvp_cpu;
    } ShaderProgram;
    `

# Links to rest of the Wiki:

[Anagame Overview](https://github.com/TrecApps/AnaGame/wiki/Anagame-(For-Windows))

### Libraries

* [TrecLib Overview](https://github.com/TrecApps/AnaGame/wiki/Library-1--TrecLib-A--Overview)
* [VideoGraphics Overview](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-A-Overview)
  * [2D DrawingBoard](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-B-DrawingBoard-(2D))
  * [2D Brushes](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-C-TBrush-and-TBitmapBrush-(2D))
  * [3D Engines](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-D-TWindowEngine-and-TArenaEngine-(3D))
  * [3D Anagame Shaders and TShaderHost](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-E-TShaderHost-and-Shaders-(3D))
  * [3D Models](https://github.com/TrecApps/AnaGame/wiki/Library-2-VideoGraphics-F-Arena-Model-(3D))
* [Anaface Overview](https://github.com/TrecApps/AnaGame/wiki/Library-3-Anaface-A-Overview)
* [Tap Overview](https://github.com/TrecApps/AnaGame/wiki/Library-4-Tap-A-Overview)

### Topics

* [TML](https://github.com/TrecApps/AnaGame/wiki/TML-Tormonscript-Markup-Language)
* [Animations](https://github.com/TrecApps/AnaGame/wiki/Topic-Animations)
* [TrecCode Overview](https://github.com/TrecApps/AnaGame/wiki/TrecCode-1-The-Libraries)
* [TrecPointers](https://github.com/TrecApps/AnaGame/wiki/TrecPointers-1-Overview)
* [Video Support](https://github.com/TrecApps/AnaGame/wiki/Video-Support-1-Overview)