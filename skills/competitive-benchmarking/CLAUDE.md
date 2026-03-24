# Skill: Competitive Ad Benchmarking                                          
                                                                                
  ## Purpose                                                                    
  Automatically track competitor ads on Google Ads Transparency Center and Meta 
  Ad Library.                                                                   
                                                                                
  ## What It Does                                                               
  1. Reads competitor list from `competition.md`                                
  2. Searches Google Ads for each competitor                                    
  3. Searches Meta Ad Library for each competitor                               
  4. Extracts: Title, Copy, CTA, Landing URL, Ad Type                           
  5. Saves to timestamped CSV files                                             
  6. Compares with previous runs to flag NEW ads                                
                                                                                
  ## Output Location                                                            
  `/data/outputs/`                                                              
                  
  ## Output Files
  - `google_ads_YYYY-MM-DD_HH-MM-SS.csv`
  - `meta_ads_YYYY-MM-DD_HH-MM-SS.csv`  

  ## Schedule                                                                   
  - Daily at 9:00 AM UTC
  - On-demand via command                                                       
                  
  ## Status
  🟢 Ready to deploy
