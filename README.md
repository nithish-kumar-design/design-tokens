<div align="center">
  <h1>🎨 @nithishkd/tokens</h1>h1>
  <p>Multi-tier design token architecture for enterprise product teams.<br/>
    Primitive → Semantic → Component. Built on Style Dictionary.</p>p>

  [![npm version](https://img.shields.io/badge/npm-v0.1.0-CB3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/package/@nithishkd/tokens)
    [![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)
      [![Style Dictionary](https://img.shields.io/badge/Style_Dictionary-3.x-000000?style=for-the-badge)](https://amzn.github.io/style-dictionary)
      </div>
      
      ---
      
      ## Install
      
      ```bash
      npm install @nithishkd/tokens
      ```
      
      ---
      
      ## Usage
      
      ### CSS Custom Properties (recommended)
      
      ```css
      @import '@nithishkd/tokens/dist/css/variables.css';
      
      .my-button {
        background-color: var(--nk-color-action-primary);
          padding: var(--nk-space-component-padding-md);
            border-radius: var(--nk-radius-md);
              font-size: var(--nk-typography-label-md-size);
              }
              ```
              
              ### SCSS Variables
              
              ```scss
              @import '@nithishkd/tokens/dist/scss/variables';
              
              .my-button {
                background-color: $nk-color-action-primary;
                  padding: $nk-space-component-padding-md;
                  }
                  ```
                  
                  ### JavaScript / TypeScript
                  
                  ```typescript
                  import tokens from '@nithishkd/tokens/dist/json/tokens.json';
                  
                  console.log(tokens.color.action.primary.value); // '#3B82F6'
                  ```
                  
                  ---
                  
                  ## Token Tiers
                  
                  ### Tier 1 — Primitive Tokens
                  Raw values. Never use directly in components.
                  
                  ```json
                  {
                    "color-blue-500": "#3B82F6",
                      "color-blue-600": "#2563EB",
                        "space-4": "16px",
                          "space-8": "32px",
                            "radius-md": "8px"
                            }
                            ```
                            
                            ### Tier 2 — Semantic Tokens
                            Aliases with intent. Use in layouts and generic styles.
                            
                            ```json
                            {
                              "color-action-primary": "{color-blue-500}",
                                "color-action-primary-hover": "{color-blue-600}",
                                  "space-layout-section": "{space-8}",
                                    "radius-interactive": "{radius-md}"
                                    }
                                    ```
                                    
                                    ### Tier 3 — Component Tokens
                                    Component-scoped aliases. Override for theming without touching components.
                                    
                                    ```json
                                    {
                                      "button-background-default": "{color-action-primary}",
                                        "button-background-hover": "{color-action-primary-hover}",
                                          "button-padding-horizontal": "{space-4}",
                                            "button-border-radius": "{radius-interactive}"
                                            }
                                            ```
                                            
                                            ---
                                            
                                            ## Token Categories
                                            
                                            | Category | CSS Prefix | Count |
                                            |---|---|---|
                                            | Color | `--nk-color-` | 120+ |
                                            | Spacing | `--nk-space-` | 40+ |
                                            | Typography | `--nk-typography-` | 60+ |
                                            | Elevation / Shadow | `--nk-elevation-` | 12 |
                                            | Border Radius | `--nk-radius-` | 8 |
                                            | Motion / Duration | `--nk-motion-` | 16 |
                                            | Z-Index | `--nk-z-` | 10 |
                                            
                                            ---
                                            
                                            ## Output Formats
                                            
                                            | Format | Path | Use Case |
                                            |---|---|---|
                                            | CSS Custom Properties | `dist/css/variables.css` | Web apps (recommended) |
                                            | SCSS Variables | `dist/scss/variables.scss` | Legacy SCSS codebases |
                                            | JSON | `dist/json/tokens.json` | JavaScript, tooling |
                                            | TypeScript types | `dist/types/tokens.d.ts` | Type-safe token access |
                                            
                                            ---
                                            
                                            ## Multi-Brand Theming
                                            
                                            ```css
                                            /* Default brand */
                                            @import '@nithishkd/tokens/dist/css/variables.css';
                                            
                                            /* Override with brand theme */
                                            @import '@nithishkd/tokens/dist/css/themes/brand-b.css';
                                            ```
                                            
                                            Themes only override semantic and component tier tokens. Primitive tokens never change.
                                            
                                            ---
                                            
                                            ## Figma Sync
                                            
                                            Tokens are synchronized from Figma Variables automatically via [`figma-token-sync`](https://github.com/nithish-kumar-design/figma-token-sync). Every Figma publish triggers a GitHub Action that opens a PR with the token diff.
                                            
                                            ---
                                            
                                            ## License
                                            
                                            MIT © [Nithish Kumar](https://github.com/nithish-kumar-design)</p></h1>
