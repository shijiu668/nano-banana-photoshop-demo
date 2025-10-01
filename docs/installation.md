# Installation Guide

## Prerequisites

- Adobe Photoshop (any recent version)
- Replicate account
- macOS or Windows 10/11

## Step 1: Set Up Replicate

### 1.1 Sign Up for Replicate

1. Visit [replicate.com](https://replicate.com)
2. Click **Sign in**
3. Select **Sign in with GitHub** (create a GitHub account if you don't have one)

### 1.2 Add Credits

1. After signing in, click your profile picture and select **Account settings**
2. Open the **Billing** tab
3. Click **Add credit** and add at least **$10**
   - Current costs per image: approximately $0.039 for Nano Banana, $0.04 for Flux Kontext Pro, and $0.08 for Flux Kontext Max
   - A $10 deposit is plenty to test the plugin
4. Click **Manage auto reload** and make sure auto reload is **disabled** to avoid unwanted charges

### 1.3 Create an API Token

1. In **Account settings**, open **API tokens**
2. Create a new token
3. **Copy** the token (you'll need to paste it in Photoshop later)

## Step 2: Purchase and Download the Script

1. Visit [nanobananapsscript.com](https://nanobananapsscript.com/#purchase)
2. Click **Get Script Now - $6.99**
3. After completing payment, download the `Banana-max.jsx` file

## Step 3: Install the Script

### macOS

Copy the script to your Photoshop Scripts folder:

```
/Applications/Adobe Photoshop [version]/Presets/Scripts/
```

Replace `[version]` with your Photoshop version (e.g., "2024")

### Windows

Copy the script to the following path:

```
C:\Program Files\Adobe\Adobe Photoshop [version]\Presets\Scripts\
```

Replace `[version]` with your Photoshop version (e.g., "2024")

### Restart Photoshop

After copying the file, restart Photoshop to load the script.

## Step 4: First-Time Setup

1. Open any Photoshop document
2. Go to **File → Scripts → Banana-max**
3. The Settings window will appear on first launch
4. Paste your Replicate API token in the settings
5. Choose a model:
   - **Nano Banana**: Fast generation with options for Foreground Color and Reference Image (Reference Image only available on macOS)
   - **Flux Kontext**: Context-aware edits with typography and lighting adjustments

## Step 5: Run Your First AI Edit

1. Create a selection in Photoshop using any selection tool
2. Go to **File → Scripts → Banana-max**
3. Enter a short, specific prompt describing what you want to generate
4. Choose a model:
   - **Nano Banana**: With options for Foreground Color and (on macOS) Reference Image. With Reference Image, you can insert an image into your selection
   - **Flux Kontext**: Context-aware edits, typography, and lighting
5. Click **Generate**
6. The result appears as a new layer on top of your original

## Optional: Set Up a Keyboard Shortcut

1. Go to **Edit → Keyboard Shortcuts**
2. In the Keyboard Shortcuts section, navigate to **File > Scripts > Banana-max**
3. Click in the field next to it and type your preferred shortcut (e.g., `Cmd+Shift+K` on macOS or `Ctrl+Shift+K` on Windows)
4. Click **OK** to save

## Tips for Getting Started

- **Keep prompts short and specific**: Mention material, color, and lighting
- **Make selections slightly larger**: Give the AI more context by making selections with softer edges
- **Try both models**: Nano Banana is great for most cases, Flux Kontext excels at typography and environmental lighting changes
- **Experiment with sketches**: Draw a simple sketch and let Nano Banana transform it into a detailed image

## Troubleshooting

### Script doesn't appear in the menu

- Confirm the `.jsx` file is in the correct Scripts folder
- Make sure you restarted Photoshop after copying the file
- Check that the file is named `Banana-max.jsx` (not .txt or other extension)

### "Invalid API token" error

- Verify you copied the complete token from Replicate
- Check for spaces before or after the token
- Try generating a new token in Replicate

### Generation fails

- Check your internet connection
- Verify your Replicate account has sufficient credits
- Ensure you have an active selection in Photoshop
- Try a simpler prompt

### Need more help?

Contact us at: support@nanobananapsscript.com

## Next Steps

Once installed, check out the [Usage Tutorial](usage.md) to learn advanced techniques and creative workflows!