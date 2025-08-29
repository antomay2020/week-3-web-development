# week-3-web-development
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Box Model & Styling Showcase</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary: #3498db;
            --secondary: #2c3e50;
            --accent: #e74c3c;
            --light: #ecf0f1;
            --dark: #2c3e50;
            --success: #2ecc71;
            --warning: #f39c12;
            --text: #333;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        
        body {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            color: var(--text);
            line-height: 1.6;
            padding: 20px;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            padding: 30px 0;
            margin-bottom: 30px;
        }
        
        h1 {
            font-size: 3rem;
            color: var(--secondary);
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }
        
        h2 {
            color: var(--primary);
            margin: 20px 0;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--primary);
        }
        
        h3 {
            color: var(--secondary);
            margin: 15px 0;
        }
        
        p {
            margin-bottom: 15px;
            line-height: 1.6;
        }
        
        .intro {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: var(--shadow);
            margin-bottom: 30px;
            text-align: center;
        }
        
        .box-model-demo {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 40px;
        }
        
        .box {
            flex: 1;
            min-width: 300px;
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: var(--shadow);
        }
        
        .box-content {
            background: var(--light);
            padding: 20px;
            border: 2px solid var(--primary);
            border-radius: 5px;
            text-align: center;
            margin-bottom: 20px;
        }
        
        .box-visual {
            height: 100px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-weight: bold;
            border-radius: 5px;
            margin: 15px 0;
            transition: all 0.3s ease;
        }
        
        .content-box {
            background: var(--primary);
            width: 200px;
            padding: 20px;
            border: 10px solid var(--secondary);
        }
        
        .border-box {
            background: var(--accent);
            width: 200px;
            padding: 20px;
            border: 10px solid var(--secondary);
            box-sizing: border-box;
        }
        
        .spacing-demo {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: var(--shadow);
            margin-bottom: 40px;
        }
        
        .spacing-visual {
            height: 100px;
            background: var(--primary);
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 20px 0;
            border-radius: 5px;
            transition: all 0.3s ease;
        }
        
        .margin-example {
            margin: 30px;
            background: var(--success);
        }
        
        .padding-example {
            padding: 30px;
            background: var(--warning);
        }
        
        .border-example {
            border: 15px solid var(--accent);
        }
        
        .styling-showcase {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 40px;
        }
        
        .card {
            flex: 1;
            min-width: 300px;
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: var(--shadow);
        }
        
        .text-styling h3 {
            color: var(--primary);
            font-size: 1.8rem;
            font-weight: 700;
            letter-spacing: 1px;
            margin-bottom: 15px;
        }
        
        .text-styling p {
            font-size: 1.1rem;
            line-height: 1.8;
            text-align: justify;
        }
        
        .background-example {
            height: 200px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-weight: bold;
            font-size: 1.2rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
            border-radius: 10px;
            margin: 15px 0;
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
        }
        
        .layout-elements {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        
        .element {
            background: var(--light);
            padding: 15px;
            border-radius: 8px;
            text-align: center;
        }
        
        .interactive-demo {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: var(--shadow);
            margin-bottom: 40px;
        }
        
        .controls {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin: 20px 0;
        }
        
        .control-group {
            flex: 1;
            min-width: 200px;
        }
        
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
        }
        
        input[type="range"] {
            width: 100%;
        }
        
        .demo-box {
            height: 150px;
            width: 150px;
            margin: 20px auto;
            background: var(--primary);
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-weight: bold;
            border-radius: 10px;
            transition: all 0.3s ease;
        }
        
        .value-display {
            text-align: center;
            font-weight: 500;
            margin-top: 5px;
        }
        
        footer {
            text-align: center;
            padding: 20px;
            margin-top: 40px;
            color: var(--secondary);
        }
        
        @media (max-width: 768px) {
            h1 {
                font-size: 2.2rem;
            }
            
            .box, .card {
                min-width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>CSS Box Model & Styling</h1>
            <p>Understanding how CSS affects layout, spacing, and appearance</p>
        </header>
        
        <section class="intro">
            <h2>The CSS Box Model</h2>
            <p>Every element in web design is a rectangular box. The CSS Box Model describes how these boxes are sized and spaced, consisting of: content, padding, border, and margin.</p>
        </section>
        
        <section class="box-model-demo">
            <div class="box">
                <h3>Content-Box (Default)</h3>
                <div class="box-content">
                    <p>Width = content width + padding + border</p>
                    <div class="box-visual content-box">200px + 40px + 20px = 260px</div>
                    <p>In the default box model, width and height only apply to the content box.</p>
                </div>
            </div>
            
            <div class="box">
                <h3>Border-Box</h3>
                <div class="box-content">
                    <p>Width = specified width (includes padding and border)</p>
                    <div class="box-visual border-box">200px (total width)</div>
                    <p>With <code>box-sizing: border-box</code>, width and height include content, padding, and border.</p>
                </div>
            </div>
        </section>
        
        <section class="spacing-demo">
            <h2>Spacing Properties</h2>
            <p>CSS provides several properties to control the spacing around elements:</p>
            
            <h3>Margin</h3>
            <p>Creates space outside the element, between the element and its neighbors.</p>
            <div class="spacing-visual">
                <div class="spacing-visual margin-example">30px margin</div>
            </div>
            
            <h3>Padding</h3>
            <p>Creates space inside the element, between the content and the border.</p>
            <div class="spacing-visual padding-example">30px padding</div>
            
            <h3>Border</h3>
            <p>Defines a boundary around the element, between padding and margin.</p>
            <div class="spacing-visual border-example">15px border</div>
        </section>
        
        <section class="styling-showcase">
            <div class="card text-styling">
                <h2>Text Styling</h2>
                <h3>Beautiful Typography</h3>
                <p>CSS provides extensive control over text appearance. You can change font family, size, weight, spacing, and more. Well-styled text improves readability and creates visual hierarchy.</p>
                <p>This paragraph demonstrates line height, text alignment, and justification. Consistent text styling throughout your website creates a professional appearance and improves user experience.</p>
            </div>
            
            <div class="card">
                <h2>Background Styling</h2>
                <p>CSS allows you to style element backgrounds with colors, gradients, and images.</p>
                <div class="background-example">
                    Gradient Background Example
                </div>
                <p>Backgrounds can create visual interest, define sections, and highlight important content.</p>
                
                <div class="layout-elements">
                    <div class="element">Element 1</div>
                    <div class="element">Element 2</div>
                    <div class="element">Element 3</div>
                    <div class="element">Element 4</div>
                </div>
            </div>
        </section>
        
        <section class="interactive-demo">
            <h2>Interactive Box Model Demo</h2>
            <p>Adjust the sliders to see how different properties affect the box model:</p>
            
            <div class="controls">
                <div class="control-group">
                    <label for="padding">Padding: <span id="padding-value">10</span>px</label>
                    <input type="range" id="padding" min="0" max="50" value="10">
                </div>
                
                <div class="control-group">
                    <label for="border">Border: <span id="border-value">5</span>px</label>
                    <input type="range" id="border" min="0" max="20" value="5">
                </div>
                
                <div class="control-group">
                    <label for="margin">Margin: <span id="margin-value">10</span>px</label>
                    <input type="range" id="margin" min="0" max="50" value="10">
                </div>
                
                <div class="control-group">
                    <label for="radius">Border Radius: <span id="radius-value">10</span>px</label>
                    <input type="range" id="radius" min="0" max="50" value="10">
                </div>
            </div>
            
            <div class="demo-box" id="demo-box">
                Box Content
            </div>
            
            <div class="value-display">
                Total width: <span id="total-width">190</span>px
            </div>
        </section>
        
        <footer>
            <p>Created with pure CSS | Box Model Demonstration</p>
            <p>Understanding these concepts is fundamental to web layout and design</p>
        </footer>
    </div>

    <script>
        // Interactive demo functionality
        document.addEventListener('DOMContentLoaded', function() {
            const paddingSlider = document.getElementById('padding');
            const borderSlider = document.getElementById('border');
            const marginSlider = document.getElementById('margin');
            const radiusSlider = document.getElementById('radius');
            const demoBox = document.getElementById('demo-box');
            
            const paddingValue = document.getElementById('padding-value');
            const borderValue = document.getElementById('border-value');
            const marginValue = document.getElementById('margin-value');
            const radiusValue = document.getElementById('radius-value');
            const totalWidth = document.getElementById('total-width');
            
            function updateBoxModel() {
                const padding = paddingSlider.value;
                const border = borderSlider.value;
                const margin = marginSlider.value;
                const radius = radiusSlider.value;
                
                // Update demo box
                demoBox.style.padding = `${padding}px`;
                demoBox.style.borderWidth = `${border}px`;
                demoBox.style.margin = `${margin}px`;
                demoBox.style.borderRadius = `${radius}px`;
                
                // Update values display
                paddingValue.textContent = padding;
                borderValue.textContent = border;
                marginValue.textContent = margin;
                radiusValue.textContent = radius;
                
                // Calculate total width (content + padding + border)
                const contentWidth = 150; // Original content width
                const total = contentWidth + (padding * 2) + (border * 2);
                totalWidth.textContent = total;
            }
            
            paddingSlider.addEventListener('input', updateBoxModel);
            borderSlider.addEventListener('input', updateBoxModel);
            marginSlider.addEventListener('input', updateBoxModel);
            radiusSlider.addEventListener('input', updateBoxModel);
            
            // Initialize
            updateBoxModel();
        });
    </script>
</body>
</html>
