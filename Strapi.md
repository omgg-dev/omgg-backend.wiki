# 📚 Strapi Documentation — OMGG Website & Backend

This documentation explains how **Strapi works within the OMGG ecosystem**, how to create and manage content, and how to properly organize assets in the media library.  
It is designed for technical and non-technical contributors who need to update or add content without touching the source code.

---

## 📖 What is Strapi?

**Strapi** is an open-source **Headless CMS** that allows you to:

- Create structured content (games, pages, media, etc.)
- Manage it through a visual interface
- Serve the content via REST or GraphQL to your website or applications
- Enable non-developers to update content without modifying the code

Within OMGG, Strapi powers the **backend of the website**, providing dynamic and multilingual content pulled directly by the Next.js frontend.

### Content Type Builder

The **Content Type Builder** in Strapi allows administrators to:

- Create new content structures (single types, collection types, components)
- Add fields (text, media, relations, dynamic zones, etc.)
- Configure advanced settings such as [internationalization](todosetlink)

Access it in the Strapi dashboard:

**Content-Type Builder**  
<img src="https://github.com/user-attachments/assets/7795990c-704a-4cc1-b09f-ac1251ce5c67" style="max-width:100%; height:auto;" />

### Content Manager

The **Content Manager** is where users **create, edit, translate, and publish content** based on the structures defined in the Content Type Builder.

Access it in the Strapi dashboard:

**Content Manager**
<img src="https://github.com/user-attachments/assets/5c480d29-1fe3-42f0-814c-e57bb1ac2fdd" style="max-width:100%; height:auto;" />

Here you can:

- Edit entries (like games, pages, platforms, genres…)
- Save drafts or publish content
- Create content for multiple languages

### Media Library

The **Media Library** stores all uploads:

- Images (PNG, JPG, WEBP, GIF, etc.)
- Files (ZIP, EXE, APK, etc.)
- Videos

To keep things clean and manageable, we use an organized folder tree. Assets must be uploaded into the correct folders depending on the project.  

Here is the recommended structure inside Strapi:

```cpp
/
├── OMGG                       // OMGG medias
├── games
│   ├── <game-name>
│   │    …
│   │   └── gallery            // Gallery of the vide game
├── Attestants
├── Companies
├   └── <company-name>
├── Articles                   // Contains all the covers of each articles with the title of the article
│   ├── /Covers
│   └── /<name_of_the_article> // For additionnal medias
└── Other
    └──Icons
```
Having consistent organization makes it much easier for both the backend and frontend to retrieve the correct files via predictable paths.

### Deployment Section

The **Deployment** section visible in Strapi’s navbar is **not used in our setup**, because deployment is handled through:

- Docker
- VPS automation
- CI/CD pipelines

Feel free to ignore that section.

---

## 🧩 Creating a New Single Type

A **Single Type** in Strapi represents content that exists **only once**, such as:

- Homepage
- About page
- Contact page
- Global (Footer, Header, etc...)

It provides:

- Full control via UI
- Multilingual support
- Ability to change page content **without editing code**

---

### Creating the Single Type

1. Go to:

**Content-Type Builder**  
<img width="313" height="1065" alt="image" src="https://github.com/user-attachments/assets/09e3627e-051e-4cc7-ae3d-bc8ed41a16f0" />

2. Click **`+` next to “Single Types”**
3. Give it a name — e.g., `Home Page`, `Contact`, `Legal`

Now you can add fields such as:

- Text
- Rich text
- Media
- Relations
- Boolean
- etc.

---

### Using Dynamic Zones

If you need more flexibility:

- Add a **Dynamic Zone**
- This allows you to mix different predefined blocks on the page

Example: a homepage might include:

- Hero banner  
- About section  
- Game carousel  
- Newsletter form

### What is a Dynamic Zone?

A **Dynamic Zone** is a flexible area where editors can choose which components appear and in which order.  

You can:
- Reuse existing components
- Create new ones

### Creating new components

Naming convention is ```<name>Section```.

Example:
- `HeroSection`
- `NewsletterSection`

You must specify the ```Layout``` category if it is a component. Please refer to the already existing components to see which category you want to specify.

After creating a new frontend block, you may need to register it inside:

> `dynamicBlockBuilder` in the **OMGG Website codebase**  
[OMGG - Website Strapi Integration Wiki](https://github.com/EnzoGrn/OMGG-Website/wiki/Strapi-Integration)

---

### Filling the Content

Once the structure is created:

1. Go to:

**Content Manager**
<img width="313" height="1065" alt="image" src="https://github.com/user-attachments/assets/1a59f76a-4048-4424-a106-b975f7f3cfdb" />

2. Select your new Single Type, in our case Lading Page
3. Enter the content
4. Click **Save**

⚠ **Important**:  
Save often! If your session expires, you may lose unsaved changes.

---

## 🌍 Internationalization (i18n)

You can create translated versions of any Single Type.

### Enable i18n for the Type

1. Go back to **Content-Type Builder**
2. Open your Single Type or your collective type
3. Go to **Advanced Settings**
4. Enable **Internationalization**

<img src="https://github.com/user-attachments/assets/851025bc-e428-421d-8381-c8a433a8a648" style="max-width:100%; height:auto;" />

### Creating Translations

1. Return to **Content Manager**
2. Select your entry
3. In the top-right corner, click:

> `+ Add new locale`

### Speeding up translation

Click the **“fill in from another local” icon** to duplicate content from another language.  

<img src="https://github.com/user-attachments/assets/bf6d41f2-5108-42a3-b7d3-362f80d22154" style="max-width:100%; height:auto;" />

Then just translate text values instead of recreating everything.

---

## 🎮 Creating a New Game Entry (Full Example)

Go to:

> **Content Manager → Game → Create new entry**

Because games reference other types, you may need to create:
- Platforms
- Genres
- Galleries
- Download entries

Below is the step-by-step process.

### Creating a New Platform

Platforms are **not translated**, so no i18n needed.

Fields include:
- name
- slug
- games
- icon

<img style="max-width:100%; height:auto;" alt="image" src="https://github.com/user-attachments/assets/6f24a9de-4051-44aa-80e6-76d207e4ad5f" />

For icons, we use **React Icons**.  
Find the correct identifier here:
- [ri](https://react-icons.github.io/react-icons/icons/ri/)
- [fa6](https://react-icons.github.io/react-icons/icons/fa6/)
- [si](https://react-icons.github.io/react-icons/icons/si/)

Example: ```ri RiWindowsFill```

When saved, the frontend will process the icon automatically.

---

### Creating a New Genre

If a genre does not exist:
1. Create a relation
2. **create the entry**
3. Add entries for each language

Fields include:
- name
- slug
- games

Slug rules: ```lowercase and spaces → underscores```
Example: ```first_person_shooter```
Once created, assign it to your game entry.

### Creating the Gallery

Images should be stored properly in the media library:

```games/<game-name>/gallery```

Examples of accepted media:

- `.gif`
- `.webp`
- `.png`
- `.jpg`

<img style="max-width:100%; height:auto;" alt="image" src="https://github.com/user-attachments/assets/f0d0d51f-a18b-483f-9b49-b34d84631a8a" />

---

### Creating the Download Entry

A download entry represents the **link used to download the game**.

Example (from Vermines): [Github Link](https://github.com/EnzoGrn/Vermines/releases/download/v2.4.1/Vermines.exe) at this location you can download 
vermines.exe.

### Completing the lasts fields

| Media | Notes |
|---|---|
| Background | Large resolution (used as page hero banner) |
| Game Illustration (PNG) | Example: 1280 × 720, landscape |

Both must be uploaded to: ```games/<game-name>/```

---

## 🌍 Adding a New Language to Strapi

1. Go to:

> **Settings → Internationalization**

2. Click **Add new locale**
3. Select the new language  
4. Save

Now you can translate any entry into the new language.

---

## Populate types in Strapi

A way to populate types in strapi is to customize controllers instead of adding parameters inside requests.

Here is a simple example of the custom controller of the LandingPage:
```jsx
/**
 * landing-page controller
 */

import { factories } from '@strapi/strapi'

export default factories.createCoreController('api::landing-page.landing-page', ({ strapi }) => ({
    async find() {
        const entity = await strapi.documents('api::landing-page.landing-page').findFirst({
            status: 'published', // Only fetch published data, not draft
            populate: {
                blocks: {
                    on: {
                        'layout.hero-section': {
                            populate: {
                                logo: true,
                                buttons: true,
                                badge: true,
                                title: true,
                                subtitle: true,
                            }
                        },
                        'layout.about': {
                            populate: {
                                callToAction: true,
                                title: true,
                                description: true,
                                text: true,
                            }
                        },
                        'layout.offers': {
                            populate: {
                                cards: {
                                    populate: {
                                        callToAction: true,
                                    },
                                },
                            }
                        },
                        'layout.partners': {
                            populate: {
                                title: true,
                            }
                        },
                        'layout.testimonials-section': {},
                        'layout.blog-section': {},
                        'layout.news-letter-form': {},
                    }
                }
            }
        })

        return { data: entity };
    }
}));

```

## 🎯 Final Notes

You now know how to:

- Create Single Types
- Use Dynamic Zones
- Manage i18n
- Create structured content (like games)
- Properly store media in the library

With this foundation you can now:

- Add new pages
- Create new game entries
- Expand content types based on project needs

If unsure, read existing examples (e.g., existing games or homepage structure) and adapt them accordingly.

---