# 🎯 Complete Prompt for Claude Code

Copy toàn bộ prompt này và paste vào Claude (hoặc Claude Code):

---

## FULL PROMPT

```
Bạn là một senior developer. Tôi cần build một affiliate postback tracking system.

REQUIREMENT:
- Nhận postbacks từ affiliate platforms (FirstPromoter, Impact, PartnerStack, AWIN, ShareASale)
- Gửi conversions tới Facebook Conversions API
- Track metrics & ROI
- Reusable cho tất cả platforms (chỉ thay payload mapping)

ARCHITECTURE:
- Node.js + Express server
- Config-driven design (PLATFORM_CONFIG)
- Generic endpoint: POST /postback/:platform
- Platform-specific payload mapping
- Facebook Conversions API integration
- Click tracking with UUID/SubId1 linking
- In-memory logging & metrics

KEY FEATURES:
1. Multi-platform support:
   - FirstPromoter: sub_id, event_type, conversion_amount
   - Impact: clickId, eventName, amount
   - PartnerStack: affiliateLink, conversionType, revenue
   - AWIN: transactionId, eventType, saleAmount
   - ShareASale: cookieId, conversionType, commissionAmount

2. Frontend integration:
   - Click tracking: POST /click
   - Generate UUID for each click
   - Extract Meta pixels (fbc, fbp)
   - Extract TikTok tracking (ttclid, ttp)
   - Get client IP (multi-provider fallback)

3. Facebook integration:
   - Conversions API v18.0
   - ViewContent event (click)
   - Purchase event (conversion)
   - PII hashing (SHA256): email, phone, name, address
   - Event deduplication
   - Error handling & retry logic

4. Metrics & Logging:
   - GET /api/logs - view all events
   - GET /api/stats - conversion rate, total value, platform breakdown
   - GET /api/platforms - list supported platforms
   - DELETE /api/logs/cleanup - clear old logs

IMPLEMENTATION DETAILS:

1. PLATFORM_CONFIG (easy to add platforms)
   - Each platform has field mapping
   - Add new platform = add config entry, no code change

2. mapPayload() function
   - Converts platform-specific to standard format
   - All platforms use same processing after this

3. sendToFacebook() function
   - Sends to Facebook Conversions API
   - Hashes PII with SHA256
   - Includes pixels for attribution
   - Timeout: 10 seconds
   - Error handling

4. Deduplication
   - Set-based tracking
   - Auto-cleanup at 10k entries
   - Prevent duplicate events

5. IP Detection
   - Multi-provider fallback
   - db-ip, ipify, ipapi, ipwho
   - Timeout: 1000-1800ms per provider
   - Promise caching

ENDPOINTS:
- GET /health - health check
- POST /postback/:platform - receive postback
- POST /click - track click
- GET /api/logs - view logs
- GET /api/stats - view statistics
- GET /api/platforms - list platforms
- DELETE /api/logs/cleanup - clear logs

ENVIRONMENT:
- FB_PIXEL_ID - Facebook pixel ID
- FB_ACCESS_TOKEN - Facebook access token
- PORT - server port (default 3000)
- WEBHOOK_SECRET - webhook validation

OUTPUT:
- production-ready server.js (~500 lines)
- All platforms integrated
- Complete with error handling
- In-memory storage (can add DB later)
- Test endpoints included
- Metrics dashboard included

STRUCTURE:
- Single file: server.js
- No external dependencies beyond: express, cors, axios, dotenv
- Config-driven (easy to modify)
- Well-commented
- Production-ready

Please provide:
1. Complete server.js code
2. Full implementation with all functions
3. All platforms integrated
4. Error handling
5. Logging
6. Metrics calculation
7. Facebook integration
8. UUID/SubId1 linking
9. PII hashing
10. IP detection with fallback

Requirements met:
✅ All 5 platforms supported
✅ Reusable architecture
✅ No hardcoding
✅ Config-driven design
✅ Production-ready
✅ Fully commented
✅ Error handling
✅ Metrics included
```

---

## HOW TO USE

### Option 1: Paste to Claude Web
1. Go to claude.ai
2. Create new conversation
3. Paste entire prompt above
4. Ask Claude to generate the server code
5. Save the response

### Option 2: Paste to Claude Code
1. Open Claude Code terminal
2. Ask Claude: "Generate server.js based on this prompt: [paste prompt]"
3. Claude generates the code
4. Save to file

### Option 3: Give Claude Context
```
Paste this prompt, then add:
"I need production-ready code. 
Make it reusable for multiple affiliate platforms.
Include complete error handling.
Add metrics calculation.
Full Facebook Conversions API integration."
```

---

## WHAT CLAUDE WILL GENERATE

You'll get back:
- ✅ server.js (complete, production-ready)
- ✅ All functions implemented
- ✅ All error handling
- ✅ All platforms integrated
- ✅ Comments & documentation
- ✅ Metrics calculation
- ✅ Facebook integration
- ✅ Ready to use immediately

---

## AFTER GETTING CODE

1. Save as `server.js`
2. Create `package.json` with:
   ```json
   {
     "name": "affiliate-postback",
     "main": "server.js",
     "scripts": {
       "start": "node server.js"
     },
     "dependencies": {
       "express": "^4.18.2",
       "cors": "^2.8.5",
       "axios": "^1.6.0",
       "dotenv": "^16.3.1"
     }
   }
   ```
3. Create `.env` with Facebook credentials
4. Run: `npm install && npm start`

---

## ALTERNATIVE: SHORT PROMPT

If above is too long, use this:

```
Build an affiliate postback server that:
1. Receives postbacks from 5 platforms (FirstPromoter, Impact, PartnerStack, AWIN, ShareASale)
2. Maps platform-specific payloads to standard format
3. Sends conversions to Facebook Conversions API
4. Tracks metrics (conversion rate, ROI)
5. Supports click tracking with UUID linking
6. Hashes PII with SHA256
7. Detects duplicates
8. Has multi-provider IP detection

Use:
- Node.js + Express
- Config-driven design (PLATFORM_CONFIG)
- Generic POST /postback/:platform endpoint
- Facebook Conversions API v18.0
- In-memory storage

Return:
- Complete server.js
- All platforms integrated
- Full error handling
- Metrics dashboard
- Production-ready

Make it reusable - easy to add new platforms without code changes.
```

---

## WHAT TO SAY TO CLAUDE

### If asking for specific features:

**"Generate the complete server.js with these requirements..."** [paste prompt]

### If asking to improve existing code:

**"Here's my server.js. Add support for [platform]. Use config-driven design so I don't need code changes for new platforms."**

### If asking to debug:

**"My server returns [error]. The code is [paste code]. How do I fix this?"**

### If asking to deploy:

**"How do I deploy this to Render.com and set up environment variables?"**

---

## TIPS FOR BETTER RESULTS

1. **Be specific** - Give exact requirements, field names, formats
2. **Give context** - Explain what it's for, how it will be used
3. **Ask for structure** - Ask for specific functions, error handling
4. **Request best practices** - Ask for security, scalability, error handling
5. **Provide examples** - Show example payloads from each platform

---

## EXPECTED RESPONSE

Claude should give you:
```javascript
const express = require('express');
const cors = require('cors');
const axios = require('axios');
const crypto = require('crypto');
require('dotenv').config();

const app = express();
app.use(express.json());
app.use(cors());

// Configuration
const FB_PIXEL_ID = process.env.FB_PIXEL_ID;
const FB_ACCESS_TOKEN = process.env.FB_ACCESS_TOKEN;

const PLATFORM_CONFIG = {
  firstpromoter: {
    clickIdField: 'sub_id',
    eventTypeField: 'event_type',
    amountField: 'conversion_amount'
  },
  // ... more platforms
};

// ... rest of code

app.listen(3000, () => console.log('Server running...'));
```

---

## IF CLAUDE GIVES PARTIAL CODE

Ask:
1. "Add error handling for Facebook API failures"
2. "Add metric calculation (/api/stats endpoint)"
3. "Add click tracking (POST /click endpoint)"
4. "Add deduplication logic"
5. "Add multi-provider IP detection"
6. "Add complete logging with /api/logs endpoint"

Claude will iterate and improve the code.

---

## FINAL STEP

Once you have the code:

1. Create folder: `mkdir affiliate-postback && cd affiliate-postback`
2. Create files:
   - `server.js` (from Claude)
   - `package.json` (from above)
   - `.env` (with FB credentials)
3. Install: `npm install`
4. Run: `npm start`
5. Test: `curl http://localhost:3000/health`

Done! 🚀

---

**That's it! Copy the prompt, give to Claude, get production-ready code back.**
```

---

## EXTRA: IF CLAUDE ASKS CLARIFICATIONS

**Expected questions & answers:**

Q: "What format for error responses?"
A: "JSON with {success: false, error: message, ...}"

Q: "How to handle missing fields?"
A: "Return 400 with field name that's missing"

Q: "Facebook API rate limiting?"
A: "Add timeout (10s), log errors, no retry loop"

Q: "Database for persistence?"
A: "For now in-memory, can add PostgreSQL later"

Q: "How often to clean up logs?"
A: "Auto-cleanup when 10k entries reached"

Q: "PII hashing - which fields?"
A: "email, phone, firstName, lastName, city, country with SHA256"

---

That's the complete prompt ready to go! 💪
