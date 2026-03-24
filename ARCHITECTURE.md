```markdown
  # Pulsecrew Marketing - Multi-Skill Architecture

  ## Folder Structure                                                           
   
  pulsecrew_marketing/                                                          
  ├── README.md                              # Main overview
  ├── ARCHITECTURE.md                        # This file
  ├── .gitignore
  │
  ├── skills/
  │   ├── competitive-benchmarking/
  │   │   ├── CLAUDE.md                                                         
  │   │   ├── competition.md
  │   │   ├── config.json                                                       
  │   │   └── templates/
  │   │       ├── google_ads_template.csv
  │   │       └── meta_ads_template.csv                                         
  │
  ├── data/                                                                     
  │   ├── outputs/                          # Generated CSVs (git ignored)
  │   └── references/
  │       └── competitor_registry.json
  │                                                                             
  └── .claude/
      └── memory/                           # Auto-generated (git ignored)      
                  
  ## How to Add New Skills

  1. Create `skills/[skill-name]/` folder
  2. Add `CLAUDE.md`, `config.json`, and skill-specific files
  3. Update README.md with new skill                                            
  4. Git commit and push
                                                                                
  ## Data Flow    

  - Inputs: `skills/[skill]/` (configs, lists)
  - Outputs: `data/outputs/` (CSVs with timestamps)
  - References: `data/references/` (structured data)
