  How to vibecode with this repo
                                                                                
  The core loop                                                               
                                                                                
  The entire setup is designed around one principle: plan before code, verify   
  after code, track everything. Here's the workflow:
                                                                                
  1. Start every session the same way                                           
  
  Open Claude Code in bandwidth-nft/ and say:                                   
                                                                              
  Read PROGRESS.md and tell me where we are.                                    
                                                                              
  The root CLAUDE.md tells Claude to do this automatically, but saying it       
  explicitly ensures it happens. Claude will summarize the current phase, what's
   passing, and what's next.                                                    
                                                                              
  2. Plan before coding (use the slash command)                                 
  
  /plan-phase 1.1                                                               
                                                                              
  This triggers the slash command that reads the plan, the module's CLAUDE.md,  
  and the relevant specs, then produces a concrete plan. Review the plan. Ask 
  questions. Push back. Don't say "go" until you understand what's about to     
  happen. This is where vibecoding goes wrong for most people — they skip the 
  plan and let the agent freestyle.

  3. Let Claude write code in milestone-sized chunks                            
   
  Once you agree on the plan, say:                                              
                                                                              
  OK, start milestone 1.1. Tests first.                                         
                                                                              
  Claude will write tests, then implementation, following the test-first        
  discipline baked into the CLAUDE.md files. Watch the output. If something
  looks off, interrupt immediately — don't wait until it's "done."              
                                                                              
  4. Verify, then record

  After Claude finishes a milestone:                                            
   
  Run the tests. If green, update PROGRESS.md and commit.                       
                                                            
  Claude knows the commit conventions (conventional commits, feature branches). 
  The /status command gives you a quick health check anytime.
                                                                                
  5. Record non-obvious decisions                           

  If something surprising came up during the milestone:                         
   
  /new-adr timeout-semantics                                                    
                                                            
  This scaffolds an ADR file. Fill it in with Claude's help. These are gold when
   you write the paper later.
                                                                                
  ---                                                       
  Key principles for effective vibecoding
                                                                                
  You are the architect, Claude is the builder. The CLAUDE.md files, plan, and
  specs are your blueprints. Claude reads them and builds to spec. Your job is: 
  - Approve plans before code starts                        
  - Catch design drift early (if Claude starts improvising, stop it)            
  - Answer the ambiguity questions Claude surfaces                  
  - Decide when to deviate from the plan (and record why in an ADR)             
                                                                                
  Work in milestones, not features. Each milestone is a testable unit. Don't    
  skip ahead. Don't let Claude do 1.2 before 1.1 is green. The phased plan      
  exists to prevent the "everything is half-done" failure mode.                 
                                                                                
  Use subagents for focused module work. When you're deep in contracts and don't
   want Claude thinking about the UI, it'll use the contracts-dev subagent. The
  subagents have narrower context and won't drift.                              
                                                            
  Shared specs are the integration contract. The four files in shared/specs/ are
   what prevent integration hell. Fill them in carefully during Phase 0
  Milestone 0.2 — that's the most important design exercise in the project.     
                                                            
  The three tracking systems don't overlap:                                     
  - git log = what changed (code history)
  - PROGRESS.md = where are we (status)                                         
  - docs/adr/ = why did we decide that (design rationale for the paper)
                                                                                
  Your first prompt to Claude (paste this in your next session inside           
  bandwidth-nft/):                                                              
                                                                                
  I've set up the repo with CLAUDE.md files, subagents, slash commands, a       
  plan in docs/plan.md, and spec stubs in shared/specs/. Before we start        
  any code:                                                                     
                                                                                
  1. Read the root CLAUDE.md, docs/plan.md, PROGRESS.md, and every              
     CLAUDE.md in the module folders. Also read the stubs in shared/specs/.
                                                                                
  2. Summarise back to me: the project goal in two sentences, the flow in       
     your own words, and the trust model. If you paraphrase any of these        
     wrong, we catch it now.                                                    
                                                                                
  3. List every ambiguity, inconsistency, or gap you found across those         
     documents. Be exhaustive — I would rather answer ten questions now         
     than rewrite things later.                                                 
                                                            
  4. Propose what Phase 0 Milestone 0.2 (filling in the four shared specs)      
     should look like concretely: what questions we need to resolve for
     each spec, and in what order.                                              
                                                                                
  Do not write any code. Do not create any files except if you need a           
  scratchpad for your own notes. I want a plan before we proceed.               
                                                                                
  This verification-first prompt is the critical step. It catches               
  misunderstandings before any code exists. That's vibecoding done right.       
                                                                            
