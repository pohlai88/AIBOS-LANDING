# 🎨 Cursor Composer Guide for Launch UI

This guide will help you use **Cursor Composer** to visually edit your Launch UI project like you would in Figma or Webflow, without manually hunting through React files.

## 🚀 Quick Start

Cursor Composer is **already built into Cursor** - no installation needed!

### How to Use Cursor Composer

1. **Open Cursor** with your `launch-ui` project
2. **Open Composer Mode** using one of these methods:
   - **Keyboard Shortcut**: Press `Ctrl + I` (Windows) or `Cmd + I` (Mac)
   - **Menu**: Go to `View` → `Composer` or `Cursor` → `Composer`
   - **Command Palette**: Press `Ctrl + Shift + P` (Windows) or `Cmd + Shift + P` (Mac), then type "Composer" and select it
   - **Sidebar**: Look for the "Composer" icon in the left sidebar (usually at the top)
3. **Describe what you want to change** in natural language
4. **Review and accept** the changes Cursor proposes

### ⚠️ Troubleshooting: If `Ctrl + I` Doesn't Work

If pressing `Ctrl + I` doesn't open Composer, try these steps:

1. **Check Keyboard Shortcuts**:
   - Press `Ctrl + K`, then `Ctrl + S` to open Keyboard Shortcuts
   - Search for "Composer" or "Open Composer"
   - Verify the shortcut is set to `Ctrl + I`
   - If it's different, note the actual shortcut

2. **Use Command Palette** (Most Reliable):
   - Press `Ctrl + Shift + P` (Windows) or `Cmd + Shift + P` (Mac)
   - Type "Composer" or "Open Composer"
   - Select the command from the list

3. **Check the Sidebar**:
   - Look at the left sidebar in Cursor
   - You should see icons at the top (Chat, Composer, etc.)
   - Click the Composer icon (usually looks like a chat bubble or document icon)

4. **Check Menu Bar**:
   - Look in the top menu: `View` → `Composer` or `Cursor` → `Composer`
   - The exact location depends on your Cursor version

5. **Update Cursor**:
   - Go to `Help` → `Check for Updates`
   - Make sure you're on the latest version

6. **Restart Cursor**:
   - Sometimes a restart fixes shortcut issues

## 📝 Example Prompts

### Example 1: Update Hero Section

```
I want to change the Landing Page Hero Section:
1. Find the Hero Section component
2. Replace the headline with 'My Amazing SaaS Product'
3. Change the description to 'The best solution for your business needs'
4. Change the primary button text from 'Get Started' to 'Start Free Trial'
5. Change the primary button color to Neon Green (#39ff14)
```

### Example 2: Modify Navigation

```
Update the Navbar:
1. Find the Navbar component
2. Add a new menu item called 'Pricing' that links to #pricing
3. Change the logo text to 'MyBrand'
4. Update the mobile menu styling to use a darker background
```

### Example 3: Customize Colors

```
I want to update the color scheme:
1. Find all primary button components
2. Change the primary color from blue to purple (#9333ea)
3. Update the hover states to use a darker purple (#7e22ce)
4. Ensure dark mode colors are also updated
```

### Example 4: Remove Sections

```
Remove sections from the landing page:
1. Find the main page component
2. Remove the 'Trusted By' logos section completely
3. Remove the Stats section
4. Keep Hero, Items, Pricing, FAQ, CTA, and Footer
```

### Example 5: Add New Section

```
Add a new testimonials section:
1. Create a new component in components/sections/testimonials/default.tsx
2. Add 3 testimonial cards with name, role, company, and quote
3. Use the same design system as other sections (shadcn/ui components)
4. Insert it between the Items section and the Pricing section on the main page
```

## 🎯 Project Structure Reference

Understanding the structure helps you write better prompts:

```
launch-ui/
├── app/
│   ├── page.tsx          # Main landing page (imports all sections)
│   ├── layout.tsx        # Root layout with theme provider
│   └── globals.css       # Global styles
├── components/
│   ├── sections/         # Page sections (Hero, Navbar, Footer, etc.)
│   │   ├── hero/
│   │   ├── navbar/
│   │   ├── pricing/
│   │   └── ...
│   └── ui/               # Reusable UI components (Button, Card, etc.)
├── config/
│   └── site.ts           # Site configuration (links, URLs)
└── lib/
    └── utils.ts          # Utility functions (cn helper)
```

## 💡 Best Practices

### 1. Be Specific

✅ **Good**: "Change the Hero section title to 'Welcome to My App' and make it larger"
❌ **Vague**: "Update the hero"

### 2. Reference Components by Name

✅ **Good**: "Update the Hero component's button variant"
❌ **Vague**: "Change the button on the homepage"

### 3. Describe Visual Changes

✅ **Good**: "Make the pricing cards wider and add a subtle shadow"
❌ **Vague**: "Fix the pricing section"

### 4. Use Section Names from the Code

The sections are:

- `Hero` - Top hero section
- `Navbar` - Navigation bar
- `Logos` - Trusted by logos
- `Items` - Feature items grid
- `Stats` - Statistics section
- `Pricing` - Pricing cards
- `FAQ` - Frequently asked questions
- `CTA` - Call to action
- `Footer` - Footer section

### 5. Reference Design System

Mention shadcn/ui components when relevant:

- "Use the Button component from shadcn/ui"
- "Style it like the other cards using the Card component"
- "Follow the same pattern as the Hero section"

## 🔧 Common Tasks

### Changing Text Content

```
Update the Hero section:
1. Change the title to 'Build Amazing Products'
2. Update the description to 'Launch faster with our tools'
3. Change button text to 'Get Started Now'
```

### Modifying Colors

```
Update the color scheme:
1. Find the primary color definition
2. Change it to #10b981 (emerald green)
3. Update all buttons and links that use the primary color
```

### Adjusting Layout

```
Modify the Items section:
1. Change from 3 columns to 4 columns on desktop
2. Reduce the gap between items
3. Make the cards taller to accommodate more content
```

### Adding Animations

```
Add animations to the Hero section:
1. Add a fade-in animation to the title
2. Make the buttons slide in from the bottom
3. Add a subtle pulse effect to the CTA button
```

## 🎨 Design System Context

This project uses:

- **Next.js 15** with App Router
- **React 19**
- **Tailwind CSS v4** for styling
- **shadcn/ui** components
- **TypeScript** for type safety
- **Lucide React** for icons

When asking for changes, Cursor Composer will:

- ✅ Maintain TypeScript types
- ✅ Follow Tailwind CSS patterns
- ✅ Use existing shadcn/ui components
- ✅ Preserve the component structure
- ✅ Keep accessibility in mind

## 🚨 Troubleshooting

### Composer doesn't find the right component

**Solution**: Be more specific about the file path or component name:

```
Find components/sections/hero/default.tsx and update the title prop
```

### Changes break the design

**Solution**: Ask Cursor to revert or be more specific:

```
The last change broke the layout. Please revert and try a different approach that maintains the responsive design.
```

### TypeScript errors after changes

**Solution**: Ask Cursor to fix types:

```
Fix any TypeScript errors in the files you just modified. Ensure all props are properly typed.
```

## 🎯 Pro Tips

1. **Start Small**: Make one change at a time to see how Composer works
2. **Review Changes**: Always review the diff before accepting
3. **Use Undo**: If something goes wrong, use `Ctrl + Z` to undo
4. **Iterate**: Refine your prompts based on results
5. **Combine with Manual Edits**: Use Composer for structure, manual edits for fine-tuning

## 📚 Next Steps

Now you're ready to use Cursor Composer! Try:

1. **Press `Ctrl + I`** (or `Cmd + I`)
2. **Type a prompt** from the examples above
3. **Review the changes** Cursor proposes
4. **Accept** if it looks good, or **refine** your prompt

Happy editing! 🚀
