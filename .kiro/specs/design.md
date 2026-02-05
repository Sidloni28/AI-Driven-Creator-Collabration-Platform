# Design Document: AI-Driven Creator-Brand Platform

## Overview

The AI-driven creator-brand platform is a serverless Micro SaaS solution that addresses structural inefficiencies in the $24B influencer marketing industry. The platform specifically targets nano (1K-10K) and micro (10K-100K) creators who face payment delays, fragmented communication, and limited discovery opportunities.

The system architecture leverages modern serverless technologies (Next.js 14, Supabase, AWS Lambda) to provide:
- **AI-powered matching** using hybrid recommendation algorithms with vector embeddings
- **Trust verification** through engagement analysis and ghost follower detection
- **Automated escrow payments** reducing settlement time from 90-365 days to 3-5 days
- **Unified communication** replacing fragmented email/DM workflows
- **Scalable infrastructure** supporting global creator-brand collaborations

The platform operates as a two-sided marketplace connecting brands seeking authentic partnerships with nano/micro creators seeking reliable opportunities and timely compensation.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        A[Next.js 14 App Router]
        B[Tailwind CSS + Shadcn/UI]
        C[React Components]
    end
    
    subgraph "API Layer"
        D[Next.js API Routes]
        E[Supabase Edge Functions]
        F[AWS Lambda Functions]
    end
    
    subgraph "Data Layer"
        G[Supabase PostgreSQL]
        H[pgvector Extension]
        I[Supabase Auth]
    end
    
    subgraph "AI/ML Services"
        J[Matching Engine]
        K[Trust Scoring System]
        L[Brief Generator]
    end
    
    subgraph "External Services"
        M[Social Media APIs]
        N[Stripe/RazorPay]
        O[Email/SMS Services]
    end
    
    A --> D
    A --> E
    D --> F
    D --> G
    E --> G
    F --> G
    G --> H
    G --> I
    D --> J
    D --> K
    D --> L
    J --> H
    K --> M
    D --> N
    D --> O
```

### Technology Stack

**Frontend:**
- Next.js 14 (App Router) - Server-side rendering and routing
- React 18 - Component framework
- Tailwind CSS - Utility-first styling
- Shadcn/UI - Accessible component library
- TypeScript - Type safety

**Backend:**
- Next.js API Routes - Primary API endpoints
- Supabase Edge Functions - Real-time operations
- AWS Lambda (optional) - Heavy AI/ML processing
- Node.js/TypeScript - Runtime environment

**Database:**
- Supabase (PostgreSQL 15+) - Primary database
- pgvector extension - Vector similarity search
- Supabase Auth - Authentication and authorization
- Row Level Security (RLS) - Data isolation

**AI/ML:**
- TensorFlow.js - Client-side ML operations
- Hugging Face Transformers - NLP models
- OpenAI API (optional) - Brief generation
- Custom Python models - Trust scoring algorithms

**Payment Processing:**
- RazorPay ESCROW+ - Primary escrow solution (India)
- Stripe Connect - Alternative payment processor
- Webhook handlers - Payment event processing

**Infrastructure:**
- Vercel - Frontend hosting and edge functions
- AWS Lambda - Heavy computation (optional)
- Supabase Cloud - Database and auth hosting
- Cloudflare CDN - Asset delivery

### Deployment Architecture

The platform uses a serverless architecture for scalability and cost efficiency:

1. **Frontend**: Deployed on Vercel with automatic edge caching
2. **API Routes**: Serverless functions on Vercel Edge Network
3. **Database**: Supabase managed PostgreSQL with automatic backups
4. **AI Processing**: Lightweight operations in Edge Functions, heavy operations in AWS Lambda
5. **Static Assets**: CDN-distributed through Cloudflare

## Components and Interfaces

### 1. AI Matching Engine

**Purpose**: Match brands with relevant creators using hybrid recommendation algorithms.

**Algorithm Design**:

The matching engine uses a two-stage approach:

**Stage 1: Candidate Generation**
- Content-based filtering using creator category embeddings
- Collaborative filtering based on historical campaign success
- Vector similarity search using pgvector for semantic matching

**Stage 2: Ranking and Scoring**
- Multi-factor scoring combining:
  - Audience demographic alignment (30% weight)
  - Engagement quality score (25% weight)
  - Content category relevance (20% weight)
  - Trust score threshold (15% weight)
  - Historical campaign success (10% weight)

**Implementation**:

```typescript
interface MatchingEngine {
  // Generate creator embeddings from profile data
  generateCreatorEmbedding(creator: Creator): Promise<number[]>;
  
  // Generate campaign requirement embeddings
  generateCampaignEmbedding(campaign: Campaign): Promise<number[]>;
  
  // Find candidate creators using vector similarity
  findCandidates(
    campaignEmbedding: number[],
    filters: MatchFilters,
    limit: number
  ): Promise<Creator[]>;
  
  // Rank candidates using multi-factor scoring
  rankCandidates(
    candidates: Creator[],
    campaign: Campaign
  ): Promise<RankedMatch[]>;
  
  // Calculate match confidence score
  calculateMatchScore(
    creator: Creator,
    campaign: Campaign
  ): Promise<MatchScore>;
}

interface MatchScore {
  overallScore: number; // 0-100
  audienceAlignment: number;
  engagementQuality: number;
  categoryRelevance: number;
  trustScore: number;
  historicalSuccess: number;
  reasoning: string[];
}

interface MatchFilters {
  categories: string[];
  minFollowers: number;
  maxFollowers: number;
  minEngagementRate: number;
  minTrustScore: number;
  locations?: string[];
  languages?: string[];
}
```

**Vector Embedding Strategy**:

Creator embeddings are generated from:
- Profile bio and content descriptions (text embeddings)
- Content category tags (categorical embeddings)
- Audience demographic data (numerical features)
- Historical engagement patterns (time-series features)

Campaign embeddings are generated from:
- Campaign brief and requirements (text embeddings)
- Target audience specifications (categorical embeddings)
- Brand category and values (text embeddings)

**Database Schema for Vector Search**:

```sql
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Creator embeddings table
CREATE TABLE creator_embeddings (
  creator_id UUID PRIMARY KEY REFERENCES creators(id),
  embedding vector(384), -- Dimension based on model
  category_tags TEXT[],
  last_updated TIMESTAMP DEFAULT NOW(),
  INDEX idx_embedding USING ivfflat (embedding vector_cosine_ops)
);

-- Campaign embeddings table
CREATE TABLE campaign_embeddings (
  campaign_id UUID PRIMARY KEY REFERENCES campaigns(id),
  embedding vector(384),
  requirements JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 2. Trust Scoring System

**Purpose**: Evaluate creator authenticity and engagement quality to prevent fraud and ensure brand safety.

**Trust Score Components**:

1. **Engagement Rate Normalization (40% weight)**
   - Formula: `(Likes + Comments) / Followers * 100`
   - Normalized by follower tier (nano/micro have higher natural ER)
   - Consistency analysis over 90-day window

2. **Ghost Follower Detection (30% weight)**
   - Analyze follower account characteristics:
     - Profile completeness (bio, profile picture, posts)
     - Account age and activity patterns
     - Follower/following ratio anomalies
   - Calculate ghost follower percentage
   - Threshold: >15% ghost followers triggers warning

3. **Engagement Consistency (20% weight)**
   - Standard deviation of engagement rates across posts
   - Sudden spikes indicate purchased engagement
   - Consistent patterns indicate authentic audience

4. **Campaign History (10% weight)**
   - Successful campaign completion rate
   - Brand satisfaction ratings
   - Deliverable quality scores

**Implementation**:

```typescript
interface TrustScoringSystem {
  // Calculate comprehensive trust score
  calculateTrustScore(creator: Creator): Promise<TrustScore>;
  
  // Analyze engagement rate with normalization
  analyzeEngagementRate(
    creator: Creator,
    posts: Post[]
  ): Promise<EngagementAnalysis>;
  
  // Detect ghost/fake followers
  detectGhostFollowers(
    creator: Creator,
    followerSample: Follower[]
  ): Promise<GhostFollowerAnalysis>;
  
  // Analyze engagement consistency
  analyzeEngagementConsistency(
    posts: Post[]
  ): Promise<ConsistencyScore>;
  
  // Update trust score (runs weekly)
  updateTrustScore(creatorId: string): Promise<void>;
}

interface TrustScore {
  overallScore: number; // 0-100
  engagementRateScore: number;
  ghostFollowerScore: number;
  consistencyScore: number;
  campaignHistoryScore: number;
  lastUpdated: Date;
  warnings: string[];
  recommendations: string[];
}

interface EngagementAnalysis {
  averageEngagementRate: number;
  normalizedEngagementRate: number; // Adjusted for follower tier
  engagementTrend: 'increasing' | 'stable' | 'decreasing';
  outlierPosts: Post[];
}

interface GhostFollowerAnalysis {
  totalFollowers: number;
  sampleSize: number;
  suspiciousFollowers: number;
  ghostFollowerPercentage: number;
  confidenceLevel: number;
  indicators: {
    incompleteProfiles: number;
    newAccounts: number;
    suspiciousRatios: number;
    inactiveAccounts: number;
  };
}
```

**Ghost Follower Detection Algorithm**:

```typescript
function detectGhostFollower(follower: Follower): boolean {
  let suspicionScore = 0;
  
  // Check profile completeness
  if (!follower.bio || follower.bio.length < 10) suspicionScore += 2;
  if (!follower.profilePicture) suspicionScore += 3;
  if (follower.postCount === 0) suspicionScore += 4;
  
  // Check account age
  const accountAge = Date.now() - follower.createdAt.getTime();
  const daysOld = accountAge / (1000 * 60 * 60 * 24);
  if (daysOld < 30) suspicionScore += 2;
  
  // Check follower/following ratio
  const ratio = follower.followingCount / follower.followerCount;
  if (ratio > 10) suspicionScore += 3; // Following many, few followers
  
  // Check activity
  if (follower.lastActiveDate) {
    const daysSinceActive = (Date.now() - follower.lastActiveDate.getTime()) / (1000 * 60 * 60 * 24);
    if (daysSinceActive > 90) suspicionScore += 2;
  }
  
  // Threshold: score >= 8 indicates likely ghost follower
  return suspicionScore >= 8;
}
```

### 3. Escrow Payment System

**Purpose**: Secure payment processing with automated release upon deliverable approval.

**Payment Flow**:

1. **Campaign Acceptance**: Brand funds are held in escrow
2. **Deliverable Submission**: Creator submits content for review
3. **Review Period**: Brand has 72 hours to approve/reject
4. **Auto-Approval**: If no action after 72 hours, auto-approve
5. **Payment Release**: Funds released to creator within 24 hours

**Implementation with RazorPay ESCROW+**:

```typescript
interface EscrowPaymentSystem {
  // Create escrow account for campaign
  createEscrow(campaign: Campaign, amount: number): Promise<EscrowAccount>;
  
  // Hold funds in escrow
  holdFunds(
    escrowId: string,
    paymentMethod: PaymentMethod
  ): Promise<Transaction>;
  
  // Release funds to creator
  releaseFunds(
    escrowId: string,
    creatorId: string,
    amount: number
  ): Promise<Transaction>;
  
  // Handle disputes
  initiateDispute(
    escrowId: string,
    reason: string,
    evidence: Evidence[]
  ): Promise<Dispute>;
  
  // Refund to brand (if deliverables rejected)
  refundToBrand(
    escrowId: string,
    amount: number,
    reason: string
  ): Promise<Transaction>;
}

interface EscrowAccount {
  id: string;
  campaignId: string;
  brandId: string;
  creatorId: string;
  amount: number;
  currency: string;
  status: 'pending' | 'held' | 'released' | 'refunded' | 'disputed';
  createdAt: Date;
  releaseScheduledAt?: Date;
}

interface Transaction {
  id: string;
  escrowId: string;
  type: 'hold' | 'release' | 'refund';
  amount: number;
  status: 'pending' | 'completed' | 'failed';
  processedAt?: Date;
  razorpayTransactionId: string;
}
```

**RazorPay ESCROW+ Integration**:

```typescript
// Initialize RazorPay ESCROW+ client
import Razorpay from 'razorpay';

const razorpay = new Razorpay({
  key_id: process.env.RAZORPAY_KEY_ID,
  key_secret: process.env.RAZORPAY_KEY_SECRET,
});

// Create escrow account
async function createEscrowAccount(
  campaign: Campaign,
  amount: number
): Promise<EscrowAccount> {
  // Create RazorPay escrow account with Axis Trustee
  const escrowAccount = await razorpay.escrow.create({
    amount: amount * 100, // Convert to paise
    currency: 'INR',
    reference_id: campaign.id,
    notes: {
      campaign_id: campaign.id,
      brand_id: campaign.brandId,
      creator_id: campaign.creatorId,
    },
  });
  
  // Store in database
  return await db.escrowAccounts.create({
    id: escrowAccount.id,
    campaignId: campaign.id,
    brandId: campaign.brandId,
    creatorId: campaign.creatorId,
    amount: amount,
    currency: 'INR',
    status: 'pending',
    razorpayAccountId: escrowAccount.id,
  });
}

// Automated release with conditions
async function scheduleAutomatedRelease(
  escrowId: string,
  deliverableSubmissionDate: Date
): Promise<void> {
  const releaseDate = new Date(deliverableSubmissionDate);
  releaseDate.setHours(releaseDate.getHours() + 72); // 72-hour review period
  
  // Schedule automated release using RazorPay workflows
  await razorpay.escrow.scheduleRelease({
    escrow_id: escrowId,
    release_at: releaseDate.toISOString(),
    conditions: {
      auto_approve: true,
      notify_brand: true,
    },
  });
}
```

### 4. Communication Hub

**Purpose**: Unified, AI-assisted communication replacing fragmented email/DM workflows.

**Features**:
- Structured messaging per campaign
- AI-suggested responses
- Automated deadline reminders
- Complete audit trail
- Real-time notifications

**Implementation**:

```typescript
interface CommunicationHub {
  // Send message in campaign thread
  sendMessage(
    campaignId: string,
    senderId: string,
    content: string,
    attachments?: File[]
  ): Promise<Message>;
  
  // Get AI-suggested responses
  getSuggestedResponses(
    campaignId: string,
    context: Message[]
  ): Promise<string[]>;
  
  // Send automated reminders
  sendDeadlineReminder(
    campaignId: string,
    hoursUntilDeadline: number
  ): Promise<void>;
  
  // Get message history
  getMessageHistory(
    campaignId: string,
    pagination: Pagination
  ): Promise<Message[]>;
}

interface Message {
  id: string;
  campaignId: string;
  senderId: string;
  senderRole: 'brand' | 'creator';
  content: string;
  attachments: Attachment[];
  timestamp: Date;
  read: boolean;
  type: 'message' | 'system' | 'reminder';
}
```

### 5. Brief Generator

**Purpose**: Automatically generate structured campaign briefs from brand inputs.

**Implementation**:

```typescript
interface BriefGenerator {
  // Generate campaign brief from brand inputs
  generateBrief(
    brandInput: BrandInput,
    creator: Creator
  ): Promise<CampaignBrief>;
  
  // Enhance brief with AI suggestions
  enhanceBrief(
    draft: CampaignBrief
  ): Promise<CampaignBrief>;
}

interface BrandInput {
  campaignGoal: string;
  targetAudience: string;
  keyMessages: string[];
  deliverables: string[];
  timeline: Date;
  budget: number;
  brandGuidelines?: string;
}

interface CampaignBrief {
  title: string;
  objective: string;
  targetAudience: AudienceProfile;
  deliverables: Deliverable[];
  timeline: Timeline;
  brandGuidelines: string;
  keyMessages: string[];
  successMetrics: Metric[];
  compensation: number;
  termsAndConditions: string;
}

interface Deliverable {
  type: 'post' | 'story' | 'reel' | 'video';
  platform: 'instagram' | 'tiktok' | 'youtube';
  quantity: number;
  specifications: string;
  dueDate: Date;
}
```

### 6. Discovery Engine

**Purpose**: Enable brands to discover creators by category, metrics, and AI recommendations.

**Implementation**:

```typescript
interface DiscoveryEngine {
  // Search creators with filters
  searchCreators(
    filters: SearchFilters,
    pagination: Pagination
  ): Promise<SearchResults>;
  
  // Get AI-powered recommendations
  getRecommendations(
    brandId: string,
    campaignContext?: Campaign
  ): Promise<Creator[]>;
  
  // Get creator portfolio
  getCreatorPortfolio(
    creatorId: string
  ): Promise<CreatorPortfolio>;
}

interface SearchFilters {
  categories: string[];
  followerRange: { min: number; max: number };
  engagementRateMin: number;
  trustScoreMin: number;
  locations: string[];
  languages: string[];
  platforms: string[];
}

interface SearchResults {
  creators: Creator[];
  total: number;
  page: number;
  pageSize: number;
  facets: {
    categories: { name: string; count: number }[];
    locations: { name: string; count: number }[];
  };
}

interface CreatorPortfolio {
  creator: Creator;
  stats: CreatorStats;
  recentCampaigns: Campaign[];
  contentSamples: Post[];
  reviews: Review[];
}
```

## Data Models

### Core Entities

**User**:
```typescript
interface User {
  id: string;
  email: string;
  role: 'creator' | 'brand' | 'admin';
  profile: CreatorProfile | BrandProfile;
  createdAt: Date;
  lastLoginAt: Date;
  emailVerified: boolean;
  phoneVerified: boolean;
}
```

**Creator Profile**:
```typescript
interface CreatorProfile {
  userId: string;
  displayName: string;
  bio: string;
  categories: string[];
  platforms: SocialPlatform[];
  followerCount: number;
  engagementRate: number;
  trustScore: number;
  location: string;
  languages: string[];
  collaborationPreferences: {
    minBudget: number;
    preferredBrands: string[];
    contentTypes: string[];
  };
  portfolio: {
    contentSamples: string[];
    previousCampaigns: string[];
  };
  paymentInfo: PaymentInfo;
}

interface SocialPlatform {
  platform: 'instagram' | 'tiktok' | 'youtube' | 'twitter';
  handle: string;
  followers: number;
  verified: boolean;
  lastSynced: Date;
}
```

**Brand Profile**:
```typescript
interface BrandProfile {
  userId: string;
  companyName: string;
  industry: string;
  website: string;
  description: string;
  logo: string;
  targetAudience: AudienceProfile;
  brandGuidelines: string;
  paymentMethod: PaymentMethod;
}

interface AudienceProfile {
  ageRange: { min: number; max: number };
  gender: string[];
  locations: string[];
  interests: string[];
}
```

**Campaign**:
```typescript
interface Campaign {
  id: string;
  brandId: string;
  creatorId?: string;
  status: CampaignStatus;
  brief: CampaignBrief;
  budget: number;
  escrowId?: string;
  deliverables: Deliverable[];
  timeline: Timeline;
  createdAt: Date;
  acceptedAt?: Date;
  completedAt?: Date;
  performanceMetrics?: PerformanceMetrics;
}

type CampaignStatus = 
  | 'draft'
  | 'matching'
  | 'pending_acceptance'
  | 'active'
  | 'in_review'
  | 'completed'
  | 'cancelled'
  | 'disputed';

interface Timeline {
  campaignStart: Date;
  deliverablesDue: Date;
  reviewDeadline: Date;
  campaignEnd: Date;
}
```

**Deliverable**:
```typescript
interface Deliverable {
  id: string;
  campaignId: string;
  type: string;
  specifications: string;
  dueDate: Date;
  status: 'pending' | 'submitted' | 'approved' | 'rejected' | 'revision_requested';
  submittedAt?: Date;
  submissionUrl?: string;
  feedback?: string;
  approvedAt?: Date;
}
```

**Trust Score Record**:
```typescript
interface TrustScoreRecord {
  creatorId: string;
  overallScore: number;
  components: {
    engagementRate: number;
    ghostFollowerScore: number;
    consistencyScore: number;
    campaignHistory: number;
  };
  calculatedAt: Date;
  warnings: string[];
  recommendations: string[];
}
```

### Database Schema

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  role TEXT NOT NULL CHECK (role IN ('creator', 'brand', 'admin')),
  created_at TIMESTAMP DEFAULT NOW(),
  last_login_at TIMESTAMP,
  email_verified BOOLEAN DEFAULT FALSE,
  phone_verified BOOLEAN DEFAULT FALSE
);

-- Creator profiles
CREATE TABLE creator_profiles (
  user_id UUID PRIMARY KEY REFERENCES users(id),
  display_name TEXT NOT NULL,
  bio TEXT,
  categories TEXT[],
  follower_count INTEGER DEFAULT 0,
  engagement_rate DECIMAL(5,2),
  trust_score DECIMAL(5,2),
  location TEXT,
  languages TEXT[],
  collaboration_preferences JSONB,
  portfolio JSONB,
  payment_info JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Brand profiles
CREATE TABLE brand_profiles (
  user_id UUID PRIMARY KEY REFERENCES users(id),
  company_name TEXT NOT NULL,
  industry TEXT,
  website TEXT,
  description TEXT,
  logo TEXT,
  target_audience JSONB,
  brand_guidelines TEXT,
  payment_method JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Social platforms
CREATE TABLE social_platforms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  creator_id UUID REFERENCES creator_profiles(user_id),
  platform TEXT NOT NULL,
  handle TEXT NOT NULL,
  followers INTEGER,
  verified BOOLEAN DEFAULT FALSE,
  last_synced TIMESTAMP,
  metrics JSONB,
  UNIQUE(creator_id, platform)
);

-- Campaigns
CREATE TABLE campaigns (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  brand_id UUID REFERENCES brand_profiles(user_id),
  creator_id UUID REFERENCES creator_profiles(user_id),
  status TEXT NOT NULL,
  brief JSONB NOT NULL,
  budget DECIMAL(10,2) NOT NULL,
  escrow_id TEXT,
  timeline JSONB NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  accepted_at TIMESTAMP,
  completed_at TIMESTAMP,
  performance_metrics JSONB
);

-- Deliverables
CREATE TABLE deliverables (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campaign_id UUID REFERENCES campaigns(id),
  type TEXT NOT NULL,
  specifications TEXT,
  due_date TIMESTAMP NOT NULL,
  status TEXT NOT NULL,
  submitted_at TIMESTAMP,
  submission_url TEXT,
  feedback TEXT,
  approved_at TIMESTAMP
);

-- Trust scores
CREATE TABLE trust_scores (
  creator_id UUID PRIMARY KEY REFERENCES creator_profiles(user_id),
  overall_score DECIMAL(5,2) NOT NULL,
  components JSONB NOT NULL,
  calculated_at TIMESTAMP DEFAULT NOW(),
  warnings TEXT[],
  recommendations TEXT[]
);

-- Messages
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campaign_id UUID REFERENCES campaigns(id),
  sender_id UUID REFERENCES users(id),
  sender_role TEXT NOT NULL,
  content TEXT NOT NULL,
  attachments JSONB,
  timestamp TIMESTAMP DEFAULT NOW(),
  read BOOLEAN DEFAULT FALSE,
  type TEXT DEFAULT 'message'
);

-- Escrow accounts
CREATE TABLE escrow_accounts (
  id TEXT PRIMARY KEY,
  campaign_id UUID UNIQUE REFERENCES campaigns(id),
  brand_id UUID REFERENCES brand_profiles(user_id),
  creator_id UUID REFERENCES creator_profiles(user_id),
  amount DECIMAL(10,2) NOT NULL,
  currency TEXT DEFAULT 'INR',
  status TEXT NOT NULL,
  razorpay_account_id TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  release_scheduled_at TIMESTAMP
);

-- Transactions
CREATE TABLE transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  escrow_id TEXT REFERENCES escrow_accounts(id),
  type TEXT NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  status TEXT NOT NULL,
  processed_at TIMESTAMP,
  razorpay_transaction_id TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_campaigns_brand ON campaigns(brand_id);
CREATE INDEX idx_campaigns_creator ON campaigns(creator_id);
CREATE INDEX idx_campaigns_status ON campaigns(status);
CREATE INDEX idx_messages_campaign ON messages(campaign_id);
CREATE INDEX idx_deliverables_campaign ON deliverables(campaign_id);
CREATE INDEX idx_social_platforms_creator ON social_platforms(creator_id);
```

### Row Level Security (RLS) Policies

```sql
-- Enable RLS
ALTER TABLE creator_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE brand_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE campaigns ENABLE ROW LEVEL SECURITY;
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;

-- Creators can only see their own profile
CREATE POLICY creator_profile_select ON creator_profiles
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY creator_profile_update ON creator_profiles
  FOR UPDATE USING (auth.uid() = user_id);

-- Brands can only see their own profile
CREATE POLICY brand_profile_select ON brand_profiles
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY brand_profile_update ON brand_profiles
  FOR UPDATE USING (auth.uid() = user_id);

-- Campaign access control
CREATE POLICY campaign_select ON campaigns
  FOR SELECT USING (
    auth.uid() = brand_id OR 
    auth.uid() = creator_id
  );

-- Message access control
CREATE POLICY message_select ON messages
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM campaigns 
      WHERE campaigns.id = messages.campaign_id 
      AND (campaigns.brand_id = auth.uid() OR campaigns.creator_id = auth.uid())
    )
  );
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### AI Matching Engine Properties

**Property 1: Matching Performance Guarantee**
*For any* campaign brief submitted by a brand, the AI matching engine should return ranked creator matches within 30 seconds, ensuring responsive user experience.
**Validates: Requirements 1.1**

**Property 2: Multi-Factor Match Scoring**
*For any* creator-campaign pair being evaluated, the match score calculation should incorporate audience demographics, engagement patterns, and content category alignment as distinct scoring factors.
**Validates: Requirements 1.2**

**Property 3: Vector Similarity Matching**
*For any* matching operation, the system should use vector embeddings and similarity calculations to compare brand requirements with creator capabilities.
**Validates: Requirements 1.3**

**Property 4: Trust Score Filtering**
*For any* set of match results, no creator with a trust score below 70% should appear in the returned matches.
**Validates: Requirements 1.4**

**Property 5: Match Transparency**
*For any* match recommendation presented to a brand, the result should include both a confidence score and reasoning explanation for the match.
**Validates: Requirements 1.5**

### Trust Scoring Properties

**Property 6: Initial Trust Score Calculation**
*For any* creator joining the platform with connected social media profiles, an initial trust score should be calculated based on their profile data.
**Validates: Requirements 2.1**

**Property 7: Ghost Follower Detection**
*For any* creator profile being analyzed, the trust scoring system should detect and quantify ghost followers using engagement pattern analysis.
**Validates: Requirements 2.2**

**Property 8: Weekly Trust Score Updates**
*For any* creator on the platform, their trust score should be recalculated at least once every 7 days to reflect current engagement patterns.
**Validates: Requirements 2.3**

**Property 9: Low Trust Score Notifications**
*For any* creator whose trust score falls below 60%, the system should send a notification with specific improvement recommendations.
**Validates: Requirements 2.4**

**Property 10: Trust Score Visibility**
*For any* creator profile viewed by a brand during selection, trust scores and authenticity metrics should be displayed.
**Validates: Requirements 2.5**

### Escrow Payment Properties

**Property 11: Escrow Payment Workflow**
*For any* campaign that is accepted by both parties, the system should: (1) hold brand payments in escrow, (2) initiate a review period not exceeding 72 hours upon deliverable submission, (3) release payment within 24 hours of approval, and (4) maintain funds in escrow if deliverables are rejected.
**Validates: Requirements 3.1, 3.2, 3.3, 3.4**

### Communication Properties

**Property 12: Automatic Brief Generation**
*For any* confirmed campaign match, the system should automatically generate a structured campaign brief containing deliverables, timelines, and requirements.
**Validates: Requirements 4.1**

**Property 13: Status Change Notifications**
*For any* campaign status change, real-time notifications should be sent to all relevant parties (brand and creator).
**Validates: Requirements 4.2**

**Property 14: Campaign Message Isolation**
*For any* campaign, all messages should be contained within a dedicated communication channel specific to that campaign.
**Validates: Requirements 4.3**

**Property 15: Deadline Reminder Timing**
*For any* campaign deliverable with a due date, automated reminders should be sent to the creator exactly 48 hours and 24 hours before the deadline.
**Validates: Requirements 4.4**

**Property 16: Communication Audit Trail**
*For any* campaign, all communications and status changes should be logged and retrievable for audit purposes.
**Validates: Requirements 4.5**

### Discovery and Onboarding Properties

**Property 17: Multi-Criteria Creator Search**
*For any* brand search query, the discovery engine should accept and process filters for content category, audience demographics, and engagement metrics.
**Validates: Requirements 5.1**

**Property 18: Onboarding Flow Completion**
*For any* new creator registration, the platform should guide them through profile verification, category selection, and portfolio creation steps.
**Validates: Requirements 5.2**

**Property 19: Creator Portfolio Display**
*For any* creator portfolio viewed by a brand, the display should include performance metrics and previous campaign success rates.
**Validates: Requirements 5.5**

### Campaign Management Properties

**Property 20: Real-Time Progress Tracking**
*For any* active campaign, real-time progress tracking with milestone completion status should be available to both brand and creator.
**Validates: Requirements 6.1**

**Property 21: Performance Metrics Collection**
*For any* campaign, the system should collect and display performance metrics including reach, engagement rate, and conversion data.
**Validates: Requirements 6.2**

**Property 22: Campaign Report Generation**
*For any* completed campaign, a comprehensive performance report should be automatically generated for the brand.
**Validates: Requirements 6.3**

**Property 23: Creator Rating System**
*For any* completed campaign, the brand should be able to submit a performance rating and feedback for the creator.
**Validates: Requirements 6.4**

**Property 24: Historical Campaign Data Retention**
*For any* campaign, historical data should be maintained and accessible for trend analysis and performance optimization.
**Validates: Requirements 6.5**

### Content Review Properties

**Property 25: Content Submission Notification Timing**
*For any* content submission by a creator, the brand should receive a notification within 15 minutes.
**Validates: Requirements 7.1**

**Property 26: Revision Feedback Communication**
*For any* content requiring revisions, feedback from the brand should be communicated to the creator through the platform's messaging system.
**Validates: Requirements 7.3**

**Property 27: Review Period Enforcement**
*For any* content submitted for review, the review period should not exceed 48 hours before automatic approval is triggered.
**Validates: Requirements 7.4**

**Property 28: Approval-Triggered Payment Release**
*For any* content approval, the payment release process should be automatically triggered within 24 hours.
**Validates: Requirements 7.5**

### Authentication and Authorization Properties

**Property 29: Registration Validation**
*For any* new user registration, the system should verify the email address and enforce strong password requirements (minimum 8 characters, mixed case, numbers, special characters).
**Validates: Requirements 8.2**

**Property 30: Role-Based Access Control**
*For any* user action, the system should enforce role-based permissions ensuring creators and brands can only access features appropriate to their role.
**Validates: Requirements 8.4**

### Social Media Integration Properties

**Property 31: Profile Sync Timing**
*For any* creator with connected social media accounts, profile data should be refreshed within 24 hours of the last update.
**Validates: Requirements 9.2**

**Property 32: API Rate Limit Compliance**
*For any* sequence of social media API calls, the system should respect rate limits and implement caching to prevent exceeding allowed request quotas.
**Validates: Requirements 9.3**

**Property 33: API Failure Graceful Degradation**
*For any* social media API failure, the system should gracefully degrade functionality and notify affected users rather than crashing.
**Validates: Requirements 9.4**

### Notification Properties

**Property 34: Multi-Event Notification Delivery**
*For any* campaign match, message receipt, deadline reminder, or payment update event, appropriate notifications should be sent to relevant users.
**Validates: Requirements 10.1**

**Property 35: Multi-Channel Critical Notifications**
*For any* critical event (payment release, campaign acceptance, deadline missed), notifications should be delivered through multiple channels including email and in-app alerts.
**Validates: Requirements 10.2**

**Property 36: Notification Delivery Timing**
*For any* notification-triggering event, the notification should be delivered to the user within 5 minutes.
**Validates: Requirements 10.4**

**Property 37: Notification History Tracking**
*For any* user, notification history should be maintained with read/unread status tracking.
**Validates: Requirements 10.5**

### Analytics and Privacy Properties

**Property 38: Analytics Privacy Compliance**
*For any* analytics data collection, the system should respect user privacy settings and consent requirements.
**Validates: Requirements 11.5**

### Security Properties

**Property 39: Audit Logging**
*For any* data access or modification operation, the system should create an audit log entry with timestamp, user, and action details.
**Validates: Requirements 12.2**

**Property 40: Security Incident Response**
*For any* detected security incident, the system should execute incident response procedures and notify affected users.
**Validates: Requirements 12.5**

### Performance Properties

**Property 41: Standard Operation Response Time**
*For any* standard user interaction (page load, form submission, search query), the system should respond within 2 seconds.
**Validates: Requirements 13.1**

### Payment Processing Properties

**Property 42: Fee Transparency**
*For any* transaction flow, all fees and charges should be clearly displayed to the user before they commit to the transaction.
**Validates: Requirements 14.1**

**Property 43: Transaction History Availability**
*For any* creator, detailed transaction history and earnings reports should be accessible through their dashboard.
**Validates: Requirements 14.3**

**Property 44: Payment Dispute Handling**
*For any* payment dispute initiated by a creator or brand, the system should follow established dispute resolution procedures.
**Validates: Requirements 14.5**

### Offline Capability Properties

**Property 45: Offline Content Access**
*For any* previously loaded content and notifications, users should be able to view them when offline through cached data.
**Validates: Requirements 15.4**

## Error Handling

### Error Categories

**1. User Input Errors**
- Invalid email formats during registration
- Weak passwords not meeting requirements
- Missing required fields in campaign briefs
- Invalid date ranges for campaigns

**Handling Strategy**: Validate inputs client-side and server-side, provide clear error messages with correction guidance, prevent form submission until errors are resolved.

**2. Authentication and Authorization Errors**
- Invalid credentials during login
- Expired session tokens
- Insufficient permissions for actions
- Unverified email attempts

**Handling Strategy**: Return appropriate HTTP status codes (401, 403), redirect to login when needed, display clear permission error messages, provide account verification links.

**3. Payment Processing Errors**
- Payment method declined
- Insufficient funds in escrow
- Payment gateway timeouts
- Currency conversion failures

**Handling Strategy**: Retry failed transactions with exponential backoff, notify users of payment failures with alternative payment options, maintain transaction state for recovery, log all payment errors for investigation.

**4. External API Errors**
- Social media API rate limits exceeded
- API authentication failures
- Network timeouts
- Invalid API responses

**Handling Strategy**: Implement circuit breaker pattern, cache API responses, gracefully degrade features when APIs unavailable, notify users of temporary limitations, queue failed requests for retry.

**5. Database Errors**
- Connection failures
- Query timeouts
- Constraint violations
- Deadlocks

**Handling Strategy**: Use connection pooling, implement query timeouts, retry transient failures, log errors for monitoring, display generic error messages to users while logging details.

**6. AI/ML Processing Errors**
- Embedding generation failures
- Model inference timeouts
- Invalid input data for models
- Model service unavailability

**Handling Strategy**: Fallback to simpler algorithms when ML fails, cache embeddings to reduce recomputation, validate inputs before model inference, provide degraded matching when AI unavailable.

### Error Response Format

All API errors follow a consistent format:

```typescript
interface ErrorResponse {
  error: {
    code: string; // Machine-readable error code
    message: string; // Human-readable error message
    details?: any; // Additional error context
    timestamp: string;
    requestId: string; // For tracking and debugging
  };
}
```

### Error Logging and Monitoring

- All errors logged with severity levels (ERROR, WARNING, INFO)
- Critical errors trigger alerts to administrators
- Error rates monitored with automated alerting thresholds
- User-facing errors tracked for UX improvement
- Payment errors escalated immediately

### Retry Strategies

**Exponential Backoff**:
- Initial retry after 1 second
- Double wait time for each subsequent retry
- Maximum 5 retry attempts
- Used for: API calls, payment processing, database operations

**Circuit Breaker**:
- Open circuit after 5 consecutive failures
- Half-open state after 30 seconds
- Close circuit after 3 successful requests
- Used for: External API integrations, payment gateways

## Testing Strategy

### Dual Testing Approach

The platform requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions
- Test specific user flows (registration, campaign creation, payment processing)
- Verify error handling for known failure scenarios
- Test integration points between components
- Validate UI component rendering and interactions

**Property-Based Tests**: Verify universal properties across all inputs
- Test correctness properties with randomized inputs
- Verify invariants hold across all valid data
- Ensure timing constraints are met consistently
- Validate security and authorization rules universally

### Property-Based Testing Configuration

**Framework**: fast-check (JavaScript/TypeScript property-based testing library)

**Configuration**:
- Minimum 100 iterations per property test
- Seed-based reproducibility for failed tests
- Shrinking enabled to find minimal failing cases
- Timeout: 30 seconds per property test

**Test Tagging**: Each property test must reference its design document property:
```typescript
// Feature: ai-creator-brand-platform, Property 1: Matching Performance Guarantee
test('AI matching returns results within 30 seconds', async () => {
  await fc.assert(
    fc.asyncProperty(
      campaignBriefArbitrary(),
      async (brief) => {
        const startTime = Date.now();
        const matches = await matchingEngine.findMatches(brief);
        const duration = Date.now() - startTime;
        expect(duration).toBeLessThan(30000);
        expect(matches.length).toBeGreaterThan(0);
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Coverage Requirements

**Unit Test Coverage**:
- Minimum 80% code coverage for business logic
- 100% coverage for payment processing code
- 100% coverage for authentication/authorization code
- Focus on edge cases and error conditions

**Property Test Coverage**:
- All 45 correctness properties must have corresponding property tests
- Each property test validates the universal behavior described
- Properties tested with diverse, randomized inputs

### Integration Testing

**API Integration Tests**:
- Test complete user flows end-to-end
- Verify database transactions and rollbacks
- Test webhook handling for payment events
- Validate real-time notification delivery

**External Service Integration**:
- Mock social media APIs for consistent testing
- Test payment gateway integration in sandbox mode
- Verify email/SMS delivery in test environment

### Performance Testing

**Load Testing**:
- Simulate 1000 concurrent users
- Test AI matching engine under load
- Verify database query performance
- Measure API response times under stress

**Stress Testing**:
- Test system behavior at capacity limits
- Verify graceful degradation under extreme load
- Test recovery after system overload

### Security Testing

**Penetration Testing**:
- SQL injection prevention
- XSS attack prevention
- CSRF token validation
- Authentication bypass attempts

**Authorization Testing**:
- Verify role-based access controls
- Test data isolation between users
- Validate Row Level Security policies

### Test Data Generation

**Arbitrary Generators** (for property-based testing):

```typescript
// Generate random creator profiles
const creatorArbitrary = (): fc.Arbitrary<Creator> =>
  fc.record({
    id: fc.uuid(),
    displayName: fc.string({ minLength: 3, maxLength: 50 }),
    followerCount: fc.integer({ min: 1000, max: 100000 }),
    engagementRate: fc.float({ min: 0.5, max: 15.0 }),
    trustScore: fc.float({ min: 0, max: 100 }),
    categories: fc.array(fc.constantFrom('fashion', 'tech', 'food', 'travel'), { minLength: 1, maxLength: 3 }),
  });

// Generate random campaign briefs
const campaignBriefArbitrary = (): fc.Arbitrary<CampaignBrief> =>
  fc.record({
    title: fc.string({ minLength: 10, maxLength: 100 }),
    objective: fc.string({ minLength: 20, maxLength: 500 }),
    budget: fc.integer({ min: 5000, max: 100000 }),
    targetAudience: audienceArbitrary(),
    deliverables: fc.array(deliverableArbitrary(), { minLength: 1, maxLength: 5 }),
  });
```

### Continuous Integration

**CI Pipeline**:
1. Run linting and type checking
2. Execute unit tests with coverage reporting
3. Run property-based tests (100 iterations each)
4. Execute integration tests
5. Run security scans
6. Deploy to staging on success

**Test Execution Time**:
- Unit tests: < 5 minutes
- Property tests: < 15 minutes
- Integration tests: < 10 minutes
- Total CI pipeline: < 30 minutes

