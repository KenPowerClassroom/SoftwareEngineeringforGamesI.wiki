```mermaid
classDiagram
    %% Core Interfaces/Abstract Classes
    class Drawable {
        <<interface>>
        +draw(RenderTarget, RenderStates) void*
    }
    
    class Transformable {
        -position: Vector2f
        -rotation: float
        -scale: Vector2f
        -origin: Vector2f
        +setPosition(x, y) void
        +setRotation(angle) void
        +setScale(x, y) void
        +setOrigin(x, y) void
        +move(x, y) void
        +rotate(angle) void
        +scale(x, y) void
        +getTransform() Transform
    }
    
    class NonCopyable {
        <<interface>>
    }
    
    class GlResource {
        <<interface>>
    }
    
    %% Window classes (from SFML/Window)
    class WindowBase {
        +create() void
        +close() void
        +isOpen() bool
        +pollEvent() bool
    }
    
    class Window {
        +setActive() bool
        +display() void
    }
    Window --|> WindowBase
    Window --|> GlResource
    
    %% Rendering Targets
    class RenderTarget {
        <<abstract>>
        +clear(color) void
        +setView(view) void
        +getView() View
        +draw(drawable) void
        +getSize() Vector2u
    }
    RenderTarget --|> NonCopyable
    
    class RenderWindow {
        +create(mode, title) void
        +close() void
        +isOpen() bool
        +display() void
        +pollEvent() bool
    }
    RenderWindow --|> Window
    RenderWindow --|> RenderTarget
    
    class RenderTexture {
        +create(width, height) bool
        +setActive() bool
        +display() void
        +getTexture() Texture
    }
    RenderTexture --|> RenderTarget
    
    %% Shape Base Class
    class Shape {
        <<abstract>>
        -fillColor: Color
        -outlineColor: Color
        -outlineThickness: float
        +setFillColor(color) void
        +setOutlineColor(color) void
        +setOutlineThickness(thickness) void
        +getPointCount() size_t*
        +getPoint(index) Vector2f*
    }
    Shape --|> Drawable
    Shape --|> Transformable
    
    %% Concrete Shapes
    class CircleShape {
        -radius: float
        +CircleShape(radius)
        +setRadius(radius) void
        +getRadius() float
        +setPointCount(count) void
    }
    CircleShape --|> Shape
    
    class RectangleShape {
        -size: Vector2f
        +RectangleShape(size)
        +setSize(size) void
        +getSize() Vector2f
    }
    RectangleShape --|> Shape
    
    class ConvexShape {
        -points: vector~Vector2f~
        +ConvexShape(pointCount)
        +setPointCount(count) void
        +setPoint(index, point) void
    }
    ConvexShape --|> Shape
    
    %% Drawable Objects
    class Sprite {
        -texture: Texture*
        -textureRect: IntRect
        +Sprite()
        +Sprite(texture)
        +setTexture(texture) void
        +setTextureRect(rect) void
        +getTexture() Texture*
        +getLocalBounds() FloatRect
    }
    Sprite --|> Drawable
    Sprite --|> Transformable
    Sprite --> Texture : uses
    
    class Text {
        -string: String
        -font: Font*
        -characterSize: unsigned int
        -fillColor: Color
        -style: Uint32
        +Text()
        +Text(string, font, size)
        +setString(string) void
        +setFont(font) void
        +setCharacterSize(size) void
        +setStyle(style) void
    }
    Text --|> Drawable
    Text --|> Transformable
    Text --> Font : uses
    
    class VertexArray {
        -vertices: vector~Vertex~
        -primitiveType: PrimitiveType
        +VertexArray(type, count)
        +append(vertex) void
        +resize(count) void
        +clear() void
        +setPrimitiveType(type) void
    }
    VertexArray --|> Drawable
    VertexArray o-- Vertex : contains
    
    class VertexBuffer {
        -buffer: unsigned int
        -size: size_t
        -primitiveType: PrimitiveType
        +create(vertexCount) bool
        +update(vertices) bool
        +setPrimitiveType(type) void
    }
    VertexBuffer --|> Drawable
    VertexBuffer --|> GlResource
    
    %% Resource Classes
    class Texture {
        -size: Vector2u
        -smooth: bool
        -repeated: bool
        +create(width, height) bool
        +loadFromFile(filename) bool
        +loadFromImage(image) bool
        +setSmooth(smooth) void
        +setRepeated(repeated) void
        +getSize() Vector2u
    }
    Texture --|> GlResource
    
    class Font {
        -library: void*
        -face: void*
        +loadFromFile(filename) bool
        +getGlyph(codePoint, size, bold) Glyph
        +getKerning(first, second, size) float
        +getLineSpacing(size) float
    }
    Font --|> GlResource
    
    class Image {
        -pixels: vector~Uint8~
        -size: Vector2u
        +create(width, height, color) void
        +loadFromFile(filename) bool
        +saveToFile(filename) bool
        +setPixel(x, y, color) void
        +getPixel(x, y) Color
        +getPixelsPtr() Uint8*
    }
    
    class Shader {
        -program: unsigned int
        +loadFromFile(filename, type) bool
        +setUniform(name, value) void
        +setUniformArray(name, array) void
    }
    Shader --|> GlResource
    Shader --|> NonCopyable
    
    %% Utility Classes
    class Color {
        +r: Uint8
        +g: Uint8
        +b: Uint8
        +a: Uint8
        +Color(red, green, blue, alpha)
    }
    
    class Vertex {
        +position: Vector2f
        +color: Color
        +texCoords: Vector2f
        +Vertex(position, color, texCoords)
    }
    Vertex o-- Color : has
    
    class Glyph {
        +advance: float
        +bounds: FloatRect
        +textureRect: IntRect
    }
    
    class Transform {
        -matrix: float[16]
        +Transform()
        +Transform(matrix)
        +translate(x, y) Transform
        +rotate(angle) Transform
        +scale(x, y) Transform
        +combine(transform) Transform
        +transformPoint(point) Vector2f
    }
    
    class View {
        -center: Vector2f
        -size: Vector2f
        -rotation: float
        -viewport: FloatRect
        +setCenter(x, y) void
        +setSize(width, height) void
        +setRotation(angle) void
        +move(x, y) void
        +rotate(angle) void
        +zoom(factor) void
    }
    
    class BlendMode {
        +colorSrcFactor: Factor
        +colorDstFactor: Factor
        +colorEquation: Equation
        +alphaSrcFactor: Factor
        +alphaDstFactor: Factor
        +alphaEquation: Equation
    }
    
    class RenderStates {
        +blendMode: BlendMode
        +transform: Transform
        +texture: Texture*
        +shader: Shader*
        +RenderStates()
    }
    RenderStates o-- BlendMode : has
    RenderStates o-- Transform : has
    RenderStates --> Texture : references
    RenderStates --> Shader : references
    
    class PrimitiveType {
        <<enumeration>>
        Points
        Lines
        LineStrip
        Triangles
        TriangleStrip
        TriangleFan
        Quads
    }
    
    %% Notes
    note for Drawable "Pure virtual interface.<br>All drawable objects<br>must implement draw()"
    
    note for Shape "Base class for all shapes.<br>Provides common properties:<br>fill color, outline,<br>transformation"
    
    note for RenderTarget "Abstract base for<br>rendering destinations.<br>Can draw any Drawable"
    
    note for RenderWindow "Main window class<br>for rendering.<br>Combines Window +<br>RenderTarget"
```