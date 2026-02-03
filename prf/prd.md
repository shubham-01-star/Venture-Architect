📄 Project Name: Venture-Architect
🚀 Tagline: From Napkin Sketch to Ship-Ready MVP in Minutes.

1. Problem Statement
Developers aur Founders ke paas ideas hote hain, lekin "Execution Paralysis" ki wajah se wo start nahi kar paate. Unhe Market Research, Business Planning, aur Initial Tech Setup (Boilerplate) karne mein hafte lag jate hain.
2. Solution Overview
Ek Generative UI Agent jo user ke kacche (raw) idea ko ek Actionable Business Plan mein badalta hai.
Pehle sawal poochta hai (Elicitation).
Fir Business Model banata hai (Canvas).
Fir Market Data lata hai (MCP).
Aur ant mein Code likhta hai (Charlie Labs).

3. Tech Stack & Architecture (Backend Heavy)
Frontend: React, Tailwind, Tambo SDK (@tambo-ai/react).
Backend: Node.js / Next.js API Routes.
Database: PostgreSQL (via Prisma).
Auth: BetterAuth (for RBAC: Guest vs Founder).
AI Orchestration: Tambo Tool Registry.
Automation Partner: Charlie Labs (for code generation).

4. Key Features (Tambo Mapping)
Feature Name
Description
Tambo Component Used
The Deep Dive
User se structured data collect karna (Idea, Budget, Target Audience).
Elicitation Block (New Feature)
The War Room
Business Model Canvas (BMC) ko interactive board par dikhana.
Canvas & Canvas Space
Market Radar
Competitors aur Trends ko visual network mein dikhana.
Graph or Map
The Architect
Backend tools jo ROI calculate karein aur competitors dhundhein.
Tool Calling & MCP
Code Gen
GitHub repo setup aur boilerplate code generate karna.
Charlie Labs Integration


5. User Journey & Workflow
Step 1: Onboarding & RBAC
User: Login karta hai via BetterAuth.
Logic: System check karta hai—Agar New User hai toh "Free Tier" (1 Project Limit). Agar Pro hai toh Unlimited.
Step 2: The Elicitation (Input)
Action: User bolta hai "I have an idea for a pet walking app."
Tambo UI: AI simple text reply nahi karta. Wo Elicitation Form render karta hai:
Field 1: Who is the customer?
Field 2: What is the monetization model?
Field 3: Tech Stack preference?
Step 3: The Generation (Processing)
Action: User form submit karta hai.
Backend Logic:
search_competitors(idea) tool call hota hai (via MCP).
calculate_financials(price, users) tool call hota hai.
Tambo UI: Chat mein streaming logs dikhte hain: "Analyzing market... Found 3 competitors... Calculating burn rate..."
Step 4: The Canvas (Visual Output)
Action: Analysis complete.
Tambo UI: Chat window shrink hoti hai aur side mein Canvas Space khulta hai.
User ko Business Model Canvas dikhta hai.
Nodes draggable aur editable hote hain.
Niche Graph hota hai: Market Difficulty vs Potential Revenue.
Step 5: The Build (Charlie Trigger)
Action: User click karta hai [Initialize Project].
Backend Logic: Tumhara backend trigger_charlie_agent() call karta hai.
Result: Chat mein ek GitHub Link aata hai: "Your MVP boilerplate is ready with Auth and Database setup."

6. Database Schema (Prisma)
Backend dev ho, ye tumhara starting point hai:
Code snippet
// User & Auth
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  role      String   @default("FOUNDER") // FOUNDER, INVESTOR
  projects  Project[]
}

// The Core Project
model Project {
  id          String   @id @default(cuid())
  name        String
  description String
  ownerId     String
  owner       User     @relation(fields: [ownerId], references: [id])
  
  // Storing the Elicitation Data
  targetAudience String?
  budget         Float?
  
  // Storing the Canvas State
  canvasData     Json?   // Nodes and Edges for the UI
  
  createdAt      DateTime @default(now())
}


7. Execution Roadmap (5 Days)
Day 1: Setup & Auth
Next.js repo init karo.
BetterAuth setup karo.
Prisma schema push karo.
Day 2: Backend Tools (The Brain)
Likho: generateBMC(idea), fetchCompetitors(query), calcRunway(budget).
Inhe Zod schema ke saath Tambo registry mein add karo.
Day 3: Tambo UI Integration
Elicitation component banao.
Canvas component setup karo (use reactflow or similar inside Tambo Canvas).
Day 4: Charlie & Polish
Charlie Labs integration ka mock banao (ya real API agar access mile).
Streaming aur loading states fix karo.
Day 5: The Demo Video
Video record karo: Idea -> Elicitation -> Canvas -> Code.
