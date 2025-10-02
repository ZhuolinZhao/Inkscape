# step by step for radar figure

Aim: plot the radar figure

![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image.png)

- File - Document Properties - set the front page width and height
- open the snapping on the right corner: it will **Snap to paths**, **nodes**, **centers**, and **intersection**.
    
    ![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%201.png)
    
- right side layers1, add two reference line, draw a horizontal and vertical line through the page center. can hide this layer later.

![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%202.png)

![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%203.png)

- add a new layer and import the figure: embed
    - Use the **Select tool (S)** to move and scale the figure.
    - Hold **Ctrl** while dragging a corner to keep the aspect ratio.
    - Use **Object → Align and Distribute (Shift + Ctrl + A)** if you want to center it exactly

![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%204.png)

- add a new layer to add the training words and arrow
    - use pen tool to draw a straight or curve line (right click to finish the line)
    - go to Fill and Stroke, stroke type can add the arrow
        - **Width**
        - **Markers → End marker**: choose a triangle arrowhead.
        - this is a line ,so go to the stroke paint —linear gradient —first stop color , second stop color and add a middle white color, then you get a gradient color from red to blue. but if you want to change the color only on arrow, it’s better to draw an arrow separately and group the line and arrow
            
            ![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%205.png)
            
    - click the text tool to add a text, and then Text-Text and front to change the front, times new roman, italic and bold, front size
    in the Fill and stroke—choose black color and **Opacity** ~100%
    - switch the select tool, Click the text **twice** to show the **rotation handles**. Drag a corner handle to rotate, or use **Object → Transform → Rotate** and type an angle 
    **Ctrl+D** to duplicate
        
        ![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%206.png)
        

![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%207.png)

- draw the first circle for cases
    - firstly use the Ellipse/arc tool to draw a circle, set the Fill to non and a grey stroke
    - With the circle selected → **Path → Object to Path**.
    - Select the **Node tool (N)**.
        
        ![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%208.png)
        
    - **Click on the circle path** — you’ll see 4 nodes.
    - **Double-click on the path** to add more nodes where you want segment breaks
    - Select each break node pair and press **Break path at selected nodes** (shift and click)
    - Then go **Path → Break Apart**.
        
        → The single circle becomes multiple separate **arc segment**
        
    - then add the arrow in both side

![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%209.png)

- add the cases name on this circle
    - small tips to solve the empty heart of the letter
    Fill— set A to 255
    
    ![Screenshot 2025-09-19 at 15.23.48.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/Screenshot_2025-09-19_at_15.23.48.png)
    
    - small tips for divide the text into two lines: adjust the distance, but how to split the lines and put it on the arc is still not solved
        
        ![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%2010.png)
        
    - add a new layer, and copy all the arcs in the last step in this layer, because we want that there is a little space  text and line .so firstly we group these arcs as a circle and zoom it a little bit
    **Ctrl+Shift + drag a corner handle** → scales them **from their shared center** while keeping their shape. then ungroup
    - the next step is use text tool to write the text and select the arc together, choose —Text—put on the path, the text will automatic located on arc with blending
    - in the lower half circle, we want to reverse the text direction, what we can do is to reverse the arc, and the adjust the position of text
    - hide the supporting arcs
        
        ![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%2011.png)
        
- add the outer ring for categories
    - firstly draw a circle, no fill , give a default stroke color
    - use the same methods to add nodes and split to several parts
    - set the color for each part
    - it’s possible to move the nodes and make some gaps?  pen tool
    - here add this gap with pen tool , some white lines
        
        ![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%2012.png)
        
- add the outer texts
    - same methods like before

![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%2013.png)

- install the extension: TexText, then can add the latex words

![image.png](step%20by%20step%20for%20radar%20figure%20272a6aa72b7780ccb172d96bee416936/image%2014.png)