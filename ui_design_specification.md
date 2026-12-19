# FloraShield UI Design Specification & Pixso AI Prompts

This document provides a highly detailed design specification for the **FloraShield - Hybrid Multi-Modal Plant Pathology Portal**. It details every screen ("slide"), component, layout structure, color scheme, and interaction flow, along with optimized prompts that you can copy-paste directly into **Pixso AI** (or other generative UI tools like Galileo AI, v0, or Midjourney) to generate professional, state-of-the-art designs.

---

## 🎨 Global Design System & Aesthetics

When prompting Pixso AI, mention these global visual constraints to ensure a cohesive, premium look across all slides:

*   **Aesthetic Theme:** Modern, clean, and high-tech. Uses a sleek dark mode with subtle glassmorphism (frosted glass, semi-transparent backgrounds with backdrop filters) and soft glowing accents.
*   **Color Palette:**
    *   `Primary (Forest Green):` HSL(142, 72%, 29%) / `#15803d` — represents plant health and nature.
    *   `Secondary (Emerald Accent):` HSL(142, 76%, 36%) / `#16a34a` — for active states, indicators, and success badges.
    *   `Background (Deep Slate):` HSL(222, 47%, 11%) / `#0b1329` — dark mode background.
    *   `Cards (Slate-Gray Glass):` HSL(217, 33%, 17%, 0.7) / `#1c2541b3` — semi-transparent glass cards.
    *   `Warning/Diseased (Amber/Orange):` HSL(24, 95%, 53%) / `#f97316` — for disease alerts and anomalies.
    *   `Danger/Critical (Red):` HSL(0, 84%, 60%) / `#ef4444` — for session logouts or severe alerts.
    *   `Text Primary:` HSL(210, 40%, 98%) / `#f8fafc` — crisp white.
    *   `Text Muted:` HSL(215, 25%, 72%) / `#94a3b8` — soft gray-blue.
*   **Typography:**
    *   `Headings:` **Outfit** or **Cabinet Grotesk** (Clean, geometric, premium).
    *   `Body Text:` **Inter** or **Plus Jakarta Sans** (Highly readable).
    *   `Monospace (Data/Telemetry):` **JetBrains Mono** or **Fira Code** (For latency numbers, telemetry, and tokens).
*   **Core UI Elements:** Rounded corners (`12px` to `16px`), thin borders (`1px solid rgba(255, 255, 255, 0.08)`), soft drop shadows (`box-shadow: 0 4px 30px rgba(0, 0, 0, 0.3)`), and smooth micro-interactions.

---

## 🖥️ Screen-by-Screen Slide Details

---

### Slide 1: The Landing Page (The Public Hub)
*The introductory screen designed to impress visitors, explain the technology, and drive access to the portal.*

#### Layout & Hierarchy
1.  **Header:**
    *   Left: Brand Logo (a clean, glowing green leaf icon 🌿) + Text "FloraShield" in a bold, modern typeface.
    *   Right: Navigation links (Features, FAQ, pricing) + a prominent semi-transparent "Sign In" button with an emerald border.
2.  **Hero Section:**
    *   **Tagline Badge:** Small pill-shaped tag reading `"AGRO-TECH NEURAL PIPELINE"` in uppercase with an emerald glow.
    *   **Hero Title:** Large, high-impact heading: `"Hybrid Multi-Modal Plant Pathology Portal"`. The words "Plant Pathology" are highlighted in a bright green gradient.
    *   **Subtitle:** Explanatory text detailing PyTorch CNN computer vision models combined with Hugging Face NLP Transformers for plant diagnostics.
    *   **Call-to-Action (CTA):** A solid emerald button `"Access Neural Portal"` that glows slightly on hover, paired with a secondary `"Explore Features"` button.
3.  **Features Grid (4 Columns):**
    *   `Card 1 (🔬 Dual-Engine Classification):` Fuses leaf image scans with symptom descriptions.
    *   `Card 2 (📋 Remediation Advisories):` Pathogen-specific recovery guidelines (viral, fungal, bacterial).
    *   `Card 3 (💾 Persisted Scanning History):` Local database diagnostic caching.
    *   `Card 4 (🛡️ Enterprise Security Guard):` Credentials-guarded dashboard session control.

#### 📝 Pixso AI Copy-Paste Prompt
> **Prompt:** Create a premium landing page UI design for a high-tech agricultural AI portal named "FloraShield". Dark mode aesthetic with `#0b1329` deep slate background. Include a modern header with a green leaf icon logo and a glowing "Sign In" button. The hero section features a prominent subtitle, a glowing tag saying "AGRO-TECH NEURAL PIPELINE", and a bright call-to-action button saying "Access Neural Portal" with a green-to-emerald gradient. Underneath, place a 4-column features grid of glassmorphic cards with rounded corners, fine borders, and icons for: Dual-Engine Classification, Remediation Advisories, Persisted Scanning History, and Enterprise Security. Clean typography (Inter and Outfit), vibrant highlights, professional and modern agricultural tech look.

---

### Slide 2: Secure Authentication Card (Sign In / Sign Up)
*A sleek, focused login card that switches dynamically between sign-in and account registration.*

#### Layout & Hierarchy
1.  **Background:** The landing page background is visible but heavily blurred (`backdrop-filter: blur(20px)`), with the auth card centered.
2.  **Auth Card (Glassmorphic Container):**
    *   **Header:** Glowing leaf icon, heading `"Sign In to Portal"` (or `"Create New Account"`), and a supportive subtitle `"Enter credentials to unlock neural diagnostics"`.
    *   **Error Banner (Hidden by default):** A thin warning banner at the top of the form: `“⚠️ Invalid username or password profiles.”` in a warm red/orange hue.
    *   **Form Fields:**
        *   `Full Name Field (Only in Sign Up):` Input field with placeholder `"e.g. John Doe"`.
        *   `Email Address Field:` Input field with placeholder `"e.g. john@example.com"`.
        *   `Password Field:` Password mask field with placeholder `"Enter secure password"`.
    *   **Session Toggle:** A custom styled checkbox `"Keep me logged in"`.
    *   **Submit Button:** Solid emerald button reading `"Access Dashboard"` or `"Register & Log In"`.
    *   **Switch Link:** Text at the bottom reading `"Don't have an account? Sign Up"` (toggles input fields).

#### 📝 Pixso AI Copy-Paste Prompt
> **Prompt:** Create a modern, centered login/signup card UI for "FloraShield". Sleek dark glassmorphism card style with 16px border-radius, frosted glass look, and a subtle glowing green outline. The top of the card has a leaf logo, a title "Sign In to Portal", and a subtitle "Enter credentials to unlock neural diagnostics". The form contains input fields for Email and Password with clean borders and subtle focus highlights. Includes a "Keep me logged in" checkbox and a solid green primary button that says "Access Dashboard". At the bottom, a clickable helper link says "Don't have an account? Sign Up". Deep dark background with high-end tech styling.

---

### Slide 3: Main Dashboard - Tab 1: Diagnostic Engine
*The core working space of the application where users upload images, write symptoms, and receive AI-generated diagnostics reports.*

#### Layout & Hierarchy
1.  **Left Sidebar (Persistent across all tabs):**
    *   **Brand Header:** Logo and name "FloraShield".
    *   **Navigation Tabs (Vertical Menu):**
        *   `🌿 Diagnostic Engine` (Active/Highlighted state, green left border).
        *   `📚 Pathology Encyclopedia`
        *   `🔬 System Analytics`
        *   `⚙️ Profile Settings`
    *   **API Server Status Indicator:** A card at the bottom showing `"API Server"` with a pulsing green dot and text `"Online"` (or a red dot and `"Offline"`).
    *   **Diagnostic History Log:** A scrollable list of past diagnoses. Each item shows the crop name, disease name, time, and confidence percentage. A small trash bin icon button 🗑️ sits at the header to clear all logs.
    *   **Architecture Stack Badge:** Lists PyTorch, CNN, Hugging Face Transformer, and Flask endpoints.
2.  **Main Content Area (Split-Screen Workspace Grid):**
    *   **Top Header:** Title `"Plant Pathology Dashboard"` and subtitle `"Hybrid Multi-Modal Diagnosis System"`. A thin yellow alert bar flashes if the server is offline: `"⚠️ Local backend offline. Diagnostic engines are unreachable."`
    *   **Column A: Diagnostic Console (Inputs):**
        *   Card Header: `"🔬 Diagnostic Console"` with description `"Provide leaf photography, textual symptoms description, or both..."`
        *   **Drag-and-Drop Image Dropzone:** A large dotted-border box containing a camera emoji 📷, text `"Upload Leaf Image"`, and `"Drag and drop or click to browse"`.
        *   **Image Preview Container (Replaces dropzone when loaded):** Shows the uploaded leaf picture with a `"Remove"` button overlay.
        *   **Symptom Textarea:** An input field with placeholder `"Describe symptoms (e.g. 'small dark spots with yellow halos on lower tomato leaves')..."`
        *   **Action Button:** A high-impact green button `"Analyze Symptoms"`.
    *   **Column B: AI Diagnosis Report (Outputs):**
        *   *State 1 (Idle):* An illustration of a report sheet, with text `"AI Diagnosis Report - Submit plant leaves or symptom descriptions to generate detailed pathology findings..."`
        *   *State 2 (Loading):* A premium shimmer skeleton loader with moving silver gradient boxes representing loading sections.
        *   *State 3 (Report Active):*
            *   **Header:** Crop type pill badge (e.g. `"Tomato"` in light green), Disease Name heading (e.g. `"Tomato Yellow Leaf Curl Virus"`), and Severity Indicator tag (e.g. `"Diseased"` in orange/red or `"Healthy"` in green).
            *   **Metrics Grid:** Three vertical cells showing:
                *   `Diagnosis Origin:` "Multi-Modal Fusion", "Computer Vision Engine", or "Text Symptom Engine".
                *   `Pathology Class:` "Viral Infection", "Fungal Infection", "Bacterial Infection", or "Pest Infestation".
                *   `Confidence Score:` Glowing numeric percentage (e.g., `95.4%`).
            *   **Remediation List:** Card block titled `"Remediation & Management Advice"` with detailed recovery bullets.
            *   **Analyzed Crop Preview:** Thumbnail of the scanned image.

#### 📝 Pixso AI Copy-Paste Prompt
> **Prompt:** Create a comprehensive dark-themed dashboard UI for an AI Plant Pathology console. 2-column layout. On the left is a persistent sidebar containing a leaf logo, vertical menu tabs (Diagnostic Engine active, Encyclopedia, Analytics, Settings), a server connection status widget with a green light saying "API Server: Online", and a scrollable diagnostic history log. The main right area is split: the left half is the "Diagnostic Console" containing a drag-and-drop leaf image upload box with a camera icon and a large text area for "Symptom Description". The right half is the "AI Diagnosis Report" showing an active diagnostic report: it displays a "Tomato" badge, disease name "Tomato Yellow Leaf Curl Virus", a bold red "Diseased" severity tag, a 3-part metrics grid (Origin, Class, Confidence: 95.4%), and a list of "Remediation & Management Advice". Sleek glassmorphism, glowing values, green accents, dark slate background.

---

### Slide 4: Tab 2: Pathology Encyclopedia
*A searchable reference database showcasing all supported crop diseases and their standard management practices.*

#### Layout & Hierarchy
1.  **Main Content Header:** Title `"Pathology Encyclopedia"` and subtitle `"Comprehensive Database of Supported Plant Diseases"`.
2.  **Filter Bar:** A wide text input field prefixed with a magnifying glass 🔍 saying `"Filter Diseases"`, with a placeholder `"Search by crop or disease name (e.g. Tomato, rust)..."`.
3.  **Encyclopedia Grid (3-Column Layout of Cards):**
    *   **Each Card contains:**
        *   Header with a Crop Badge (e.g., "Apple", "Potato", "Corn", "Grape") and a leaf icon.
        *   Card Title: The specific disease name (e.g., "Cedar Apple Rust", "Early Blight", "Esca Black Measles", "Healthy State").
        *   Description: Detailed text on the biological pathogen (e.g., causes, symptoms, effects).
        *   Toggle Button: `"View Care Tips ↓"` or `"Hide Care Tips ↑"`.
        *   Collapsible Box (Active when toggled): Shows `"Recovery Steps:"` followed by organic treatment instructions and chemical spray advisories.

#### 📝 Pixso AI Copy-Paste Prompt
> **Prompt:** Create a grid-based UI design for a "Pathology Encyclopedia" page within a dashboard. Dark theme `#0b1329`. The top features a large header and a sleek search/filter bar with a magnifying glass icon reading "Filter Diseases". Below, display a 3-column grid of glassmorphic cards representing plant diseases. Each card has a green crop label badge (like "Tomato" or "Apple"), a disease title (like "Early Blight" or "Cedar Apple Rust"), a short description of the pathogen, a secondary button saying "View Care Tips", and an expandable section revealing detailed recovery bullet points. High-end modern UI, grid system, clean card styling.

---

### Slide 5: Tab 3: System Analytics
*A professional telemetry dashboard visualizing machine learning model performance and requests pipeline metrics.*

#### Layout & Hierarchy
1.  **Main Content Header:** Title `"System Analytics"` and subtitle `"Model Speeds, Validation Rates, and Core Metrics"`.
2.  **Telemetry Cards (4-Column Layout):**
    *   `Card 1 (Total Pipeline Requests):` Value `"128"` with trend line `"↑ 14% this week"`.
    *   `Card 2 (Avg Inference Latency):` Value `"0.14s"` with green sub-label `"Optimal performance"`.
    *   `Card 3 (Image Classification Accuracy):` Value `"94.8%"` with sub-label `"On validation set"`.
    *   `Card 4 (NLP Transformer Accuracy):` Value `"92.1%"` with sub-label `"On symptoms catalog"`.
3.  **Graph Card:**
    *   Header: `"🔬 Neural Inference Validation Curves"` with description `"Simulated real-time tracking of computer vision classification loss vs epochs"`.
    *   Plot Viewport: A beautiful dark mock line graph visualizing the model's loss function dropping from `0.8` to `0.045` over `30` training epochs. The line is a glowing neon cyan-to-green gradient.

#### 📝 Pixso AI Copy-Paste Prompt
> **Prompt:** Create a high-tech "System Analytics" dashboard UI screen. Dark mode theme. At the top, show four key telemetry indicator cards side-by-side: Total Pipeline Requests (128), Avg Inference Latency (0.14s in glowing green), Image Model Accuracy (94.8%), and NLP Transformer Accuracy (92.1%). Below these cards, place a large card displaying a glowing neon line graph representing machine learning training curves. The graph depicts "Loss Convergence" dropping steadily to 0.045 across 30 epochs with a glowing neon cyan line. Futuristic telemetry UI, dashboard analytics, developer dashboard aesthetic.

---

### Slide 6: Tab 4: Profile Settings
*An administrative panel displaying logged-in pathologist details and security session controllers.*

#### Layout & Hierarchy
1.  **Main Content Header:** Title `"Profile Settings"` and subtitle `"Manage Account Details and Security Sessions"`.
2.  **User Information Group Card:**
    *   Card Title: `"👤 User Information"`.
    *   Row 1: Label `"Account Name"` | Value `"Guest User"` (or custom name).
    *   Row 2: Label `"Email Address"` | Value `"guest@florashield.ai"`.
    *   Row 3: Label `"Session Token Type"` | Value `"Local persisted remember_me token"` in a monospace font tag.
3.  **Danger Zone Card (Red Tinted Border):**
    *   Card Title: `"⚠️ Security Portal Control"` in soft red text.
    *   Description: `"Disconnect the current secure session. Unauthenticated browsers will be locked out."`
    *   Row Item: Label `"End Diagnostic Session"` with description `"Clears remember me cookie cache logs from this browser"`.
    *   Action Button: A solid red button labeled `"Log Out Session"`.

#### 📝 Pixso AI Copy-Paste Prompt
> **Prompt:** Design a clean dashboard settings UI screen for "Profile Settings". Dark mode theme. The top section contains a card labeled "User Information" with rows listing Account Name (Guest User), Email Address (guest@florashield.ai), and Session Token Type (remember_me token in mono font). The bottom section is a "Danger Zone" card with a red border containing the title "Security Portal Control", and an action row to "End Diagnostic Session" with a solid red button that says "Log Out Session". Modern administrative UI layout, clean card rows, subtle dividers.

---

### Slide 7: Flora AI Assistant Chat Widget (Floating Overlay)
*A persistent, voice-enabled assistant overlay that translates conversations and answers crop-care questions.*

#### Layout & Hierarchy
1.  **Floating Action Button (FAB):** A small circular button floating in the bottom-right corner of the window. Green gradient background with a friendly robot emoji 🤖.
2.  **Chat Panel Overlay (Appears on click in bottom-right):**
    *   **Header:**
        *   Left: Assistant Icon 🌿, Title `"Flora Assistant"`, and green `"Online"` pulsing dot.
        *   Right:
            *   Language Select Dropdown: A compact dropdown selector showing `English` active (includes Hindi, Telugu, Tamil, Spanish, French, German, Chinese, Japanese, Korean, Arabic).
            *   Voice Output Button: Speaker icon 🔊 (highlighted green when active to speak responses).
            *   Close Button: A clean `✕` mark to collapse the widget.
    *   **Messages Viewport:** Scrollable chat feed with dual-colored speech bubbles:
        *   `Agent Bubble (Left):` Gray-blue bubble with text.
        *   `User Bubble (Right):` Emerald-green bubble with text.
        *   Each bubble has a tiny timestamp at the bottom (e.g. `"07:30 PM"`).
        *   `Typing Indicator (Conditional):` Three pulsing dots showing the agent is thinking.
    *   **Messages Input Area:**
        *   Text Field: Placeholders saying `"Type or speak a message..."`.
        *   Microphone Icon Button 🎙️: Turns red/pulsing when voice dictation is listening.
        *   Send Icon Button ➤: Clean arrow icon.

#### 📝 Pixso AI Copy-Paste Prompt
> **Prompt:** Create a floating AI chat assistant widget UI overlay in the bottom right corner of a dashboard. The chat panel has a clean rounded glassmorphism style. The header has a leaf icon, title "Flora Assistant", a pulsing green "Online" indicator, a language dropdown selector, a speaker sound icon, and a close cross icon. The main chat feed displays user messages in green bubbles on the right and AI assistant messages in dark gray bubbles on the left. The bottom input area has a text field reading "Type or speak a message...", a microphone icon button (highlighted red for voice dictation), and a paper airplane send button. Compact, modern, overlays on top of a darker dashboard background.
