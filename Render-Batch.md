<html>
<body>
<!--StartFragment--><h1>RenderBatch Documentation</h1>
<h2>Overview</h2>
<p>The <code>RenderBatch</code> class is part of the <code>june.graphics</code> package and is responsible for managing and rendering batches of sprites in a 2D rendering system. It optimizes rendering performance by grouping multiple sprites into a single batch, reducing the number of OpenGL draw calls. Each batch contains a fixed number of sprites and manages GPU resources like Vertex Array Objects (VAOs), Vertex Buffer Objects (VBOs), and textures.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Class Details</li>
<li>Fields</li>
<li>Constructors</li>
<li>Methods
<ul>
<li>Public Methods</li>
<li>Private Methods</li>
</ul>
</li>
<li>Vertex Layout</li>
<li>Usage</li>
<li>Notes</li>
</ol>
<hr>
<h2>Class Details</h2>
<ul>
<li><strong>Package</strong>: <code>june.graphics</code></li>
<li><strong>Dependencies</strong>:
<ul>
<li><code>june.components.SpriteRenderer</code></li>
<li><code>june.core.EngineServices</code></li>
<li><code>org.joml.Vector2f</code></li>
<li><code>org.joml.Vector4f</code></li>
<li>OpenGL (via LWJGL)</li>
</ul>
</li>
<li><strong>Purpose</strong>: To batch multiple sprites for optimized rendering using OpenGL.</li>
</ul>
<hr>
<h2>Fields</h2>
<h3>Constants</h3>

Field Name | Type | Description
-- | -- | --
POS_SIZE | int | Number of floats used for position (x, y).
COLOR_SIZE | int | Number of floats used for color (RGBA).
TEX_CORDS_SIZE | int | Number of floats used for texture coordinates (u, v).
TEX_ID_SIZE | int | Number of floats used for the texture ID.
VERTEX_SIZE | int | Total number of floats per vertex (9).
VERTEX_SIZE_BYTES | int | Total byte size of a vertex (9 floats).


<p><strong>Total</strong>: 9 floats per vertex.</p>
<hr>
<h2>Usage</h2>
<h3>Example</h3>
<div class="MarkdownCodeBlock_container__nRn2j"><div class="MarkdownCodeBlock_codeBlock__rvLec force-dark"><div class="MarkdownCodeBlock_codeHeader__zWt_V"><div class="MarkdownCodeBlock_languageName__4_BF8">java</div><div class="MarkdownCodeBlock_codeActions__wvgwQ"><button class="button_root__TL8nv button_ghost__YsMI5 button_sm__hWzjK button_center__RsQ_o button_showIconOnly-compact-below___fiXt MarkdownCodeBlock_codeActionButton__xJBAg" type="button"><svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m21.205 7.556-5.291-5.265A.995.995 0 0 0 15.209 2h-6.5a1 1 0 0 0-1 1v2.235h2V4h4.503v4.265a1 1 0 0 0 1 1H19.5v5.5h-1.209v2H20.5a1 1 0 0 0 1-1v-7.5a.998.998 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865V5.409Z"></path><path d="m15.996 12.791-5.291-5.265a1 1 0 0 0-.705-.29H3.5a1 1 0 0 0-1 1V21a1 1 0 0 0 1 1h11.791a1 1 0 0 0 1-1v-7.5a1 1 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865v-1.856ZM4.5 20V9.235h4.503V13.5a1 1 0 0 0 1 1h4.288V20H4.5Z"></path></svg><span class="button_label__mCaDf">Copy</span></button></div></div><div class="" data-collapsed="unknown"><pre class="MarkdownCodeBlock_preTag__QMZEO" style="display: block; overflow-x: auto; background: rgb(43, 43, 43); color: rgb(248, 248, 242); padding: 0.5em;"><code class="MarkdownCodeBlock_codeTag__5BV0Z" style="white-space: pre;"><span style="color: rgb(212, 208, 171);">// Create a RenderBatch with a capacity of 100 sprites</span><span>
</span><span>RenderBatch batch = </span><span style="color: rgb(220, 198, 224);">new</span><span> RenderBatch(</span><span style="color: rgb(245, 171, 53);">100</span><span>);
</span>
<span></span><span style="color: rgb(212, 208, 171);">// Initialize GPU resources</span><span>
</span>batch.initGPU();

<span></span><span style="color: rgb(212, 208, 171);">// Create a SpriteRenderer and add it to the batch</span><span>
</span><span>SpriteRenderer sprite1 = </span><span style="color: rgb(220, 198, 224);">new</span><span> SpriteRenderer(...);
</span>batch.addSpriteToBatch(sprite1);

<span></span><span style="color: rgb(212, 208, 171);">// Render the batch</span><span>
</span>batch.render();
</code></pre></div></div></div>
<hr>
<h2>Notes</h2>
<ol>
<li>The class assumes textures are limited to 8 slots due to OpenGL restrictions.</li>
<li>This implementation uses dynamic buffering (<code>GL_DYNAMIC_DRAW</code>) to re-upload data when sprites are modified.</li>
<li>For best performance, ensure sprites are grouped logically to minimize texture binding and shader switching.</li>
</ol>
<hr>
<p>This format is well-suited for GitHub Wikis, offering clear, structured, and easy-to-navigate documentation.</p><!--EndFragment-->
</body>
</html>