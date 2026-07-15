# Job Pipeline Target Companies

Master list of 305 companies scanned daily for SWE/SDE openings.

**Target profile:** Software Engineer / SDE / SWE role, 0-3 YOE, 30+ LPA (India) or USD-equivalent (remote), 500+ employees preferred.

**Legend for salary flags:**
- `Y` = clears 30 LPA at L1/L2 (0-3 YOE) — verified
- `Y~` = clears at SDE2 / 1-3 YOE but SDE1 is below
- `~` = borderline (25-30 LPA range, or limited data)
- `H` = high-comp exception (frontier AI / HFT) — USD remote or very high India comp
- `N` = below 30 LPA at 0-3 YOE (kept for completeness / future YOE)
- `<500` = under 500 employees, kept because high-quality / high-comp

**Scraper strategy per ATS:**
- Greenhouse: `https://boards-api.greenhouse.io/v1/boards/{slug}/jobs`
- Lever: `https://api.lever.co/v0/postings/{slug}?mode=json`
- Ashby: `https://api.ashbyhq.com/posting-api/job-board/{slug}`
- SmartRecruiters: `https://api.smartrecruiters.com/v1/companies/{slug}/postings`
- Workday: `https://{sub}.wd{N}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs`
- Own/custom: per-company RSS feed or search endpoint

---

## Section 1 — Greenhouse ATS

Endpoint: `https://boards-api.greenhouse.io/v1/boards/{slug}/jobs?content=true`

| # | Company | Slug | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|------|------------------------|-----------|------|-------|
| 1 | Stripe | `stripe` | L1 ~55L, L2 ~95L | 9K | Y | Bangalore office |
| 2 | Airbnb | `airbnb` | G7 ~35L, G8 ~65L | 7K | Y | Bangalore office |
| 3 | Coinbase | `coinbase` | IC3 ~42-46L, IC4 ~65-78L | 4K | Y | Bengaluru + remote |
| 4 | DoorDash | `doordashusa` | E4 ~53L, E5 ~75L | 9K | Y | Bangalore (Infantry Rd) |
| 5 | Twitch | `twitch` | ~30-60L | 2.5K | Y | Amazon-owned, Bangalore |
| 6 | GitLab | `gitlab` | ~70-78L (all-remote) | 2K | Y | Fully remote, India OK |
| 7 | Dropbox | `dropbox` | ~40-60L | 2.5K | Y~ | Limited India, mostly remote |
| 8 | Razorpay | `razorpaysoftwareprivatelimited` | SE ~15-30L, Sr ~40-65L | 3.5K | Y~ | Bangalore HQ |
| 9 | Postman | `postman` | ~25-45L | 750 | Y~ | Bangalore/SF |
| 10 | Chargebee | `chargebee` | ~20-45L | 1K | Y~ | Chennai/Bangalore |
| 11 | Freshworks | `freshworks` | ~14-45L, median ~27L | 5.5K | Y~ | Chennai HQ |
| 12 | MoEngage | `moengage` | SE ~22-40L, Sr ~30L | 750 | Y~ | Bangalore |
| 13 | CleverTap | `clevertap` | Sr SE ~28L, Staff ~40L | 600 | Y~ | Mumbai/Bangalore |
| 14 | Innovaccer | `innovaccer` | SE1 ~14L, SE2 ~31L | 1.7K | Y~ | Noida |
| 15 | InMobi | `inmobi` | ~15-30L | 1.8K | Y~ | Bangalore |
| 16 | Gupshup | `gupshup` | ~15-25L | 1K | ~ | Bangalore |
| 17 | upGrad | `upgrad` | ~10-20L | 4.5K | N | Mumbai |
| 18 | Scaler | `scaler` | ~20-35L | 1K | Y~ | Bangalore |
| 19 | Sigmoid | `sigmoid` | ~12-25L | 1K | ~ | Bangalore |
| 20 | Perfios | `perfios` | ~12-25L | 1.5K | ~ | Bangalore |
| 21 | Twilio | `twilio` | IC1 ~27L, IC3 ~47-76L | 7.5K | Y~ | Bangalore |
| 22 | MongoDB | `mongodb` | ~15-40L | 5K | Y~ | Gurugram + Bangalore |
| 23 | Cloudflare | `cloudflare` | L3 ~61L, L4 ~92L | 4K | Y | Bangalore |
| 24 | Fivetran | `fivetran` | IC1 ~25L, IC3 ~54L | 1.3K | Y | Bangalore |
| 25 | DigitalOcean | `digitalocean98` | ~20-40L | 1.5K | Y~ | Hyderabad + Bangalore |
| 26 | Netlify | `netlify` | Remote incl. India | 250 | H, <500 | Under 500, remote |
| 27 | Fastly | `fastly` | Some India remote | 1K | ~ | Limited India |
| 28 | New Relic | `newrelic` | P2 ~33L, P3 ~42-52L | 2.5K | Y | Hyderabad |
| 29 | Okta / Auth0 | `okta` | SE1 ~25L, SE2 ~45L | 6K | Y~ | Bangalore |
| 30 | Snyk | `snyk` | ~25-45L | 1.2K | Y~ | Some India presence |
| 31 | HackerOne | `hackerone` | Fully remote | 500 | ~ | Remote incl. India |
| 32 | Bugcrowd | `bugcrowd` | Some India remote | 350 | ~, <500 | Under 500 |
| 33 | Verkada | `verkada` | ~25-40L | 2.5K | ~ | US-heavy, some India |
| 34 | Anthropic | `anthropic` | US ~$200-350K; India office 2026 (GTM only so far) | 1.5K | H | Bengaluru office announced |
| 35 | OpenAI | `openai` | US $250-500K, no India | 3.5K | H | No India SWE hiring |
| 36 | Scale AI | `scaleai` | US mostly | 1.5K | H | GTM-only India |
| 37 | Together AI | `togetherai` | US/remote $180-300K | 250 | H, <500 | Under 500 |
| 38 | Fireworks AI | `fireworksai` | US/remote ~$200-300K | 150 | H, <500 | Under 500 |
| 39 | Groq | `groqcareers` | US mostly ~$180-280K | 400 | H, <500 | Under 500 |
| 40 | Cerebras | `cerebras` | US + small Bangalore team; 30-60L India | 500 | Y~ | Bangalore R&D |
| 41 | Character.AI | `characterai` | US only | 150 | H, <500 | Under 500 |
| 42 | Weights & Biases | `weightsandbiases` | Remote incl. India ~40-60L | 400 | Y, <500 | Under 500, India remote |
| 43 | Glean | `gleanwork` | Bangalore ~30-60L | 1K | Y | India office confirmed |
| 44 | Vercel | `vercel` | Remote L1 ~$185K (~1.5Cr) | 600 | Y | Remote incl. India |
| 45 | Amplitude | `amplitude` | India office ~30-50L | 800 | Y | Bangalore hub |
| 46 | Mixpanel | `mixpanel` | India office ~25-45L | 350 | Y~, <500 | Bangalore team |
| 47 | Airtable | `airtable` | US mostly | 700 | H | Limited India |
| 48 | Figma | `figma` | US-heavy; some APAC | 1.5K | H | No India office confirmed |
| 49 | PlanetScale | `planetscale` | US remote-forward | 200 | H, <500 | Under 500 |
| 50 | Zapier | `zapier27` | Fully remote | 800 | Y | Remote-first |
| 51 | Front | `frontapp` | US/EU | 350 | H, <500 | Under 500 |
| 52 | Superhuman | `superhuman` | US remote | 150 | H, <500 | Under 500 |
| 53 | Airbyte | `airbyte` | Remote incl. India | 200 | H, <500 | Under 500, remote |
| 54 | Sourcegraph | `sourcegraph41` | Fully remote ~$150-200K USD | 250 | Y, <500 | Under 500, remote |
| 55 | XTX Markets | `xtxmarketstechnologies` | Mumbai; very high comp | 250 | Y, <500 | Under 500 but marquee HFT |
| 56 | AlphaGrep Securities | `alphagrepsecurities` | Very high HFT comp | 300 | Y, <500 | Gurugram HFT |
| 57 | Emergent Labs | `emergentlabsinc` | US-heavy | 100 | H, <500 | Small AI infra |

---

## Section 2 — Lever ATS

Endpoint: `https://api.lever.co/v0/postings/{slug}?mode=json`

| # | Company | Slug | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|------|------------------------|-----------|------|-------|
| 58 | Meesho | `meesho` | SWE I ~26L, SWE II ~40L | 1.8K | Y~ | Bangalore |
| 59 | Palantir | `palantir` | Very high comp | 4K | H | Limited India remote |
| 60 | Mistral AI | `mistral` | EU-based, occasional remote | 250 | H, <500 | EU-focused |
| 61 | Delhivery | `delhivery` | SE ~17L, Sr ~21L | 60K total | N | Mostly ops |
| 62 | Urban Company | `urbancompany` | ~18-35L | 1.5K | Y~ | Gurgaon |
| 63 | Ola Electric | `olaelectric` | ~15-30L | 4K | ~ | Bangalore |
| 64 | BlackBuck | `blackbuck` | ~15-25L | 1.5K | ~ | Bangalore |
| 65 | PharmEasy | `pharmeasy` | ~15-30L | 2K | ~ | Mumbai |
| 66 | NoBroker | `nobroker` | ~15-30L | 2.5K | ~ | Bangalore |
| 67 | OfBusiness | `ofbusiness` | ~15-30L | 2.5K | ~ | Gurgaon |
| 68 | Bizongo | `bizongo` | SE ~19L | 1K | N | Mumbai |

---

## Section 3 — Ashby ATS

Endpoint: `https://api.ashbyhq.com/posting-api/job-board/{slug}`

| # | Company | Slug | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|------|------------------------|-----------|------|-------|
| 69 | CRED | `cred` | SE ~22-45L | 1K | Y~ | Bangalore |
| 70 | Rippling | `rippling` | L5 ~45L, L6 ~80L, L7 ~1.2Cr | 4K | Y | Bengaluru + Pune eng center |
| 71 | Notion | `notion` | India contractors ~32L | 800 | ~ | Not remote-friendly |
| 72 | Linear | `linear` | Fully remote, strict | 150 | H, <500 | Under 500 |
| 73 | Ramp | `ramp` | US mostly ~$180-280K | 1K | H | Very selective |
| 74 | Deel | `deel` | Global remote ~$100-180K | 5K | Y | Remote-first |
| 75 | Brex | `brex` | US + small India | 1.2K | Y~ | Some India remote |
| 76 | Mercury | `mercury` | US only, no India | 800 | H | US work-auth req |
| 77 | Retool | `retool` | US mostly | 350 | H, <500 | Under 500 |
| 78 | Reddit | `reddit` | India remote ~$150-200K equiv | 2K | Y | Limited India hiring |
| 79 | Perplexity | `perplexity` | US remote $200-400K | 250 | H, <500 | Under 500 |
| 80 | OpenAI (some roles) | `openai` | US $250-500K | 3.5K | H | Also on Greenhouse |
| 81 | Cohere | `cohere` | Canada/UK/US, some remote | 450 | H, <500 | Under 500 |
| 82 | ElevenLabs | `elevenlabs` | Remote India OK $150-250K | 300 | Y, <500 | Under 500 |
| 83 | Anysphere (Cursor) | `anysphere` | US $200-400K + equity | 300 | H, <500 | Under 500, $2B ARR |
| 84 | Cognition (Devin) | `cognition` | US mostly ~$250-400K | 100 | H, <500 | Under 500 |
| 85 | Harvey | `harvey` | US/UK, no India | 300 | H, <500 | Under 500, $5B val |
| 86 | Poolside | `poolside` | Paris/US remote | 150 | H, <500 | Under 500 |
| 87 | Supabase | `supabase` | Global remote $100-180K | 150 | Y, <500 | Under 500, global remote |
| 88 | Modal Labs | `modallabs` | US remote $180-300K | 80 | H, <500 | Under 500 |
| 89 | Replicate | `replicate` | Remote-friendly | 50 | H, <500 | Under 500 |
| 90 | Sarvam AI | `sarvam` | Bangalore ~40-84L (fresher verified) | 150 | Y, <500 | India-native |
| 91 | Krutrim (Ola) | `krutrim` | Bangalore ~30-70L | 300 | Y, <500 | India-native |
| 92 | ShareChat | `sharechat` | SE I ~29-52L, Staff ~78L | 2K | Y | Bangalore |
| 93 | Fi Money (Epifi) | `epifi` | ~25-45L | 500 | Y~ | Bangalore |
| 94 | INDmoney | `indmoney` | ~15-30L | 500 | ~ | Gurgaon |
| 95 | Slice | `slice` | ~20-40L | 600 | Y~ | Bangalore |
| 96 | Jar | `jar` | ~18-32L | 250 | ~, <500 | Bangalore |
| 97 | Smallcase | `smallcase` | ~20-35L | 400 | Y~, <500 | Bangalore |
| 98 | Apna | `apna` | ~15-30L | 500 | ~ | Bangalore |
| 99 | Pocket FM | `pocketfm` | ~25-45L | 600 | Y~ | Bangalore |
| 100 | Khatabook | `khatabook` | ~15-30L | 500 | ~ | Bangalore |
| 101 | Ola Cabs | `olacabs` | ~15-35L | 5K | Y~ | Bangalore |

---

## Section 4 — SmartRecruiters ATS

Endpoint: `https://api.smartrecruiters.com/v1/companies/{slug}/postings`

| # | Company | Slug | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|------|------------------------|-----------|------|-------|
| 102 | Zomato / Eternal | `Zomato1` | SDE1 ~15-27L, SDE2 ~38-46L | 5K | Y~ | Gurgaon/Bangalore |
| 103 | ServiceNow | `ServiceNow` | IC1-IC2 ~29-54L | 22K | Y~ | Hyderabad/Bangalore |

---

## Section 5 — Workday ATS

Endpoint pattern: `https://{sub}.wd{N}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs`

| # | Company | Workday URL / Tenant | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|-------|------------------------|-----------|------|-------|
| 104 | Uber | uber.wd5.myworkdayjobs.com | SWE-I ~36L | 32K | Y | Bangalore/Hyderabad |
| 105 | Salesforce | salesforce.wd12.myworkdayjobs.com/External_Career_Site | SDE1 ~25L, SDE2 ~38L | 73K | Y~ | Hyderabad/Bangalore |
| 106 | Adobe | adobe.wd5.myworkdayjobs.com/external_experienced | SWE2 ~33L | 30K | Y | Bangalore/Noida |
| 107 | LinkedIn | microsoft.wd5.myworkdayjobs.com (LinkedIn tenant) | SWE-1 ~45L | 19K | Y | Bangalore |
| 108 | CrowdStrike | crowdstrike.wd5.myworkdayjobs.com/crowdstrikecareers | SE-I ~30-40L TC | 8K | Y~ | Hyderabad/Bangalore |
| 109 | Palo Alto Networks | paloaltonetworks.wd1.myworkdayjobs.com | SWE entry ~34L | 14K | Y | Bangalore |
| 110 | Splunk | splunk.wd5.myworkdayjobs.com | P2 ~31-50L | 7K | Y | Hyderabad/Bangalore |
| 111 | BrowserStack | browserstack.wd3.myworkdayjobs.com/External | SDE1 ~20-26L, SDE2 ~35L | 1.5K | Y~ | Mumbai |
| 112 | Oracle | oracle.wd1.myworkdayjobs.com | IC1 ~25-30L, IC2 ~35-45L | 30K | Y~ | Bangalore/Hyderabad |
| 113 | Cisco | cisco.wd5.myworkdayjobs.com | Grade 5 ~19-30L | 90K | Y~ | Bangalore/Hyderabad/Pune |
| 114 | VMware / Broadcom | broadcom.wd1.myworkdayjobs.com | MTS1 ~28-32L | 100K | ~ | Bangalore |
| 115 | Workday | workday.wd5.myworkdayjobs.com | ~25-35L | 18K | Y~ | Hyderabad |
| 116 | SAP Labs India | sap.wd3.myworkdayjobs.com | ~18-24L | 20K | N | Below band |
| 117 | Zscaler | zscaler.wd12.myworkdayjobs.com | SWE-I ~17-19L | 9K | N | Mohali/Blr, entry below band |
| 118 | PayPal | paypal.wd1.myworkdayjobs.com | SWE ~22-32L | 30K | ~ | Chennai/Bangalore |
| 119 | Mastercard | mastercard.wd1.myworkdayjobs.com | SWE ~22-32L | 30K | ~ | Pune/Bangalore |
| 120 | Target | target.wd5.myworkdayjobs.com | ~22-32L | 4K | ~ | Bangalore |
| 121 | Walmart Global Tech | walmart.wd5.myworkdayjobs.com | ~22-32L | 10K | ~ | Bangalore/Chennai |
| 122 | Intel | intel.wd1.myworkdayjobs.com | ~20-30L | 10K | ~ | Bangalore/Hyderabad |
| 123 | Sprinklr | sprinklr.wd1.myworkdayjobs.com | ~15-40L | 4.5K | Y~ | Gurgaon/Bangalore |
| 124 | Fractal Analytics | fractal.wd1.myworkdayjobs.com/Careers | ~8-18L | 5K | N | Below band (analytics) |
| 125 | Wells Fargo | wf.wd1.myworkdayjobs.com/WellsFargoJobs | L1 ~23L, L2 ~22L, L4 ~48L | 40K India | Y~ | Hyderabad/Bangalore |
| 126 | Bank of America | boafinancial.wd1.myworkdayjobs.com | SE1 ~13L, SE2 ~23L | 14K India | ~ | Chennai/Hyd/Mumbai |
| 127 | Citi | citi.wd5.myworkdayjobs.com | C10-C11 ~22-30L, C13 ~42-60L | 30K India | Y~ | Pune/Mumbai/Blr/Chennai |
| 128 | Deutsche Bank | db.wd3.myworkdayjobs.com | Analyst ~18L, VP ~50-68L | 10K India | Y~ | Pune/Bangalore/Mumbai |
| 129 | Barclays | barclays.wd3.myworkdayjobs.com | BA3 ~15L, BA5 ~34-47L | 25K India | Y~ | Pune/Chennai major |
| 130 | Nomura | nomura.wd3.myworkdayjobs.com | L1 ~15L, L2 ~18-23L | 7K India | N | Powai Mumbai |
| 131 | HSBC | hsbc.wd3.myworkdayjobs.com | SE avg ~18L | 40K India | ~ | Pune/Hyderabad/Bangalore |
| 132 | Standard Chartered | scb.wd3.myworkdayjobs.com | ~15-30L | 25K India | ~ | Bangalore/Chennai |
| 133 | State Street | statestreet.wd1.myworkdayjobs.com | ~12-25L | 8K India | ~ | Bangalore |
| 134 | BlackRock | blackrock.wd1.myworkdayjobs.com/BlackRock_Professional | SE avg ~24L, up to ~71L | 4K India | Y~ | Gurugram Aladdin eng |
| 200 | Morgan Stanley | ms.wd5.myworkdayjobs.com | Assoc ~21-28L | 80K | ~ | Bangalore/Mumbai (moved from Custom — Workday domain) |

---

## Section 6 — Custom / Proprietary ATS (Own Careers Page)

These require per-company scrapers or RSS feeds. Ordered by priority (highest-comp first).

| # | Company | Careers URL | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|-------------|------------------------|-----------|------|-------|
| 135 | Google | careers.google.com (RSS: careers.google.com/jobs/feed.xml) | L3 ~40L | 180K | Y | Bangalore/Hyderabad |
| 136 | Meta | metacareers.com | E3 ~60L | 70K | Y | Bangalore |
| 137 | Amazon | amazon.jobs | SDE1 ~30-32L, SDE2 ~65L | 1.5M | Y | Bangalore/Hyderabad |
| 138 | Microsoft | careers.microsoft.com | SDE1 ~30-35L, SDE2 ~55L | 220K | Y | Hyderabad/Bangalore |
| 139 | Apple | jobs.apple.com | ICT2 ~35-45L | 160K | Y | Hyderabad |
| 140 | Atlassian | atlassian.com/careers (join.atlassian.com) | P30 ~41L | 12K | Y | Bangalore |
| 141 | Netflix | jobs.netflix.com | ~60-100L (very limited India) | 12K | H | Remote only mostly |
| 142 | Nvidia | nvidia.com/careers | IC1 ~20-27L, IC2 ~37L | 35K | Y~ | Bangalore/Pune/Hyderabad |
| 143 | Databricks | databricks.com/careers | L3 ~62L | 5K | Y | Bangalore |
| 144 | Confluent | confluent.io/careers | L2/L3 ~50-80L | 3.5K | Y | Bangalore |
| 145 | HashiCorp | hashicorp.com/jobs | L2 ~40-50L | 1.5K | Y | Bangalore (IBM now) |
| 146 | Rubrik | rubrik.com/careers | L3 floor ~65L | 3K | Y | Bangalore |
| 147 | SentinelOne | careers.sentinelone.com | SWE ~69-75L | 2.5K | Y | Hyderabad |
| 148 | Elastic | elastic.co/careers | SWE floor ~57L | 3.5K | Y | Bangalore |
| 149 | Intuit | jobs.intuit.com | SDE1 ~30L | 17K | Y | Bangalore |
| 150 | Datadog | careers.datadoghq.com | SWE-1 ~30-35L | 6K | Y~ | Hyderabad |
| 151 | ByteDance / TikTok | careers.tiktok.com | SWE ~25-40L | 10K | Y~ | Mumbai/Bangalore |
| 152 | Bloomberg | bloomberg.avature.net/careers | SWE ~30-42L | 20K | Y | Mumbai/Pune (Avature) |
| 153 | Goldman Sachs | goldmansachs.com/careers | Analyst ~28-35L | 44K | Y~ | Blr/Hyd/Mumbai |
| 154 | DE Shaw | deshaw.com/careers | SWE ~29-40L | 2.5K | Y | Hyderabad |
| 155 | Tower Research Capital | towerresearch.com/careers | SWE ~38-49L | 1K | Y | Gurugram HFT |
| 156 | Graviton Research | gravitonresearch.com/careers | SWE ~50-84L | 500 | Y | Gurugram HFT (India-founded) |
| 157 | WorldQuant | worldquant.com/careers | QR/SWE ~40-56L | 1K | Y | Mumbai |
| 158 | Millennium Management | mlp.com/careers | Quant Dev ~30-35L | 5K | Y~ | Hyderabad |
| 159 | Citadel Securities | citadelsecurities.com/careers | SWE ~30-50L est. | 3K | Y | Gurugram |
| 160 | IMC Trading | imc.com/careers | SWE ~35-50L (intern ₹12.5L/mo 2026) | 1.2K | Y | Mumbai/Pune |
| 161 | Optiver | optiver.com/join-us/jobs | SWE ~35-50L | 1.6K | Y | Mumbai (India office 2024) |
| 162 | Squarepoint Capital | squarepoint-cap.com/careers | SWE ~35-50L | 1K | Y | Bangalore |
| 163 | Akuna Capital | akunacapital.com/careers | SWE ~35-55L | 1K | Y | Chennai |
| 164 | Quadeye | quadeye.com/careers | Entry up to ₹90L/yr (₹7.5L/mo) | 500 | Y | Gurugram HFT |
| 165 | Hudson River Trading | hudsonrivertrading.com/careers | Very high comp | 700 | Y | Mumbai |
| 166 | Jump Trading | jumptrading.com/careers | Very high comp | 1K | Y | Mumbai HFT |
| 167 | Point72 (Cubist) | careers.point72.com | ~40-100L | 2.7K | Y | Bengaluru Cubist eng |
| 168 | Two Sigma | careers.twosigma.com | Small/no India | 2K | ~ | Very limited India |
| 169 | Jane Street | janestreet.com/join-jane-street | No India office | 2.5K | H | Skip if strict India-only |
| 170 | Flipkart | flipkartcareers.com | SDE1 ~23L, SDE2 ~33L | 15K | Y~ | Bangalore |
| 171 | Swiggy | careers.swiggy.com | SDE1 ~14-22L, SDE2 ~35L | 5K | Y~ | Bangalore |
| 172 | PhonePe | phonepe.com/careers | SWE1 ~27-35L | 4K | Y | Bangalore |
| 173 | Dream11 | dream11.com/jobs | SDE1 ~25L, SDE2 ~53L | 1K | Y~ | Mumbai |
| 174 | Zepto | zepto.com/careers | SWE1 ~34-41L | 3K | Y | Bangalore |
| 175 | Groww | groww.in/careers | SDE1 ~18-30L, SDE2 ~40L | 2K | Y~ | Bangalore |
| 176 | Juspay | juspay.io/careers | SDE1 ~15-27L, SDE2 ~35L | 700 | Y~ | Bangalore |
| 177 | Games24x7 | games24x7.com/careers | SDE1 ~20-30L, SDE2 ~40L | 1K | Y~ | Mumbai |
| 178 | Zerodha | careers.zerodha.com | SWE ~9-17L (Sr ~50L) | 1.5K | N | Bangalore |
| 179 | Yellow.ai | yellow.ai/career | ~25-45L | 750 | Y~ | Bangalore |
| 180 | Digit Insurance | godigit.com/careers | ~15-30L | 2.5K | Y~ | Bangalore |
| 181 | Ather Energy | careers.atherenergy.com/jobs | ~12-25L | 2.5K | ~ | Bangalore |
| 182 | MakeMyTrip | careers.makemytrip.com | ~15-30L | 3.5K | Y~ | Gurgaon |
| 183 | Nykaa | careers.nykaa.com | ~15-30L | 4K | Y~ | Mumbai/Bangalore |
| 184 | PolicyBazaar | policybazaar.com/careers | ~8-25L | 10K | N | Gurgaon (mostly below band) |
| 185 | Pine Labs | careers.peakxv.com/jobs/pine-labs | ~15-30L | 2.5K | Y~ | Noida |
| 186 | PayU | corporate.payu.in/careers | Assoc ~12L, Lead ~54L | 5K | ~ | Bangalore/Gurgaon |
| 187 | Uniphore | uniphore.com/careers | ~15L median | 700 | N | Chennai |
| 188 | Rebel Foods | via careers page | ~11L | 4K | N | Mumbai |
| 189 | Icertis | via iaaviz.fa.ocs.oraclecloud.com | ~9L | 2.5K | N | Pune |
| 190 | Whatfix | whatfix.com/careers | ~24-42L | 700 | Y~ | Bangalore |
| 191 | LeadSquared | leadsquared.com/careers | ~8-20L | 1K | N | Bangalore |
| 192 | Darwinbox | via `darwinbox` slug (Greenhouse) | ~8-15L | 1.5K | N | Hyderabad |
| 193 | WinZO | winzogames.com/careers | ~20-35L | 700 | Y~ | Delhi |
| 194 | MPL | mpl.live/careers | ~20-35L | 900 | Y~ | Bangalore |
| 195 | Samsung R&D India | samsung.com/careers | SWE ~20-30L | 10K | ~ | Bangalore/Noida |
| 196 | Qualcomm | qualcomm.com/careers | SWE ~25-35L | 10K | Y~ | Hyderabad/Bangalore |
| 197 | AMD | amd.com/careers | SWE ~25-35L | 5K | Y~ | Bangalore/Hyderabad |
| 198 | Shopify | shopify.com/careers | Remote SWE ~40-60L | 10K | Y | Fully remote |
| 199 | JPMorgan Chase | jpmc.fa.oraclecloud.com | Associate ~28-32L | 300K | Y~ | Blr/Mumbai/Hyd |
| 201 | PagerDuty | pagerduty.com/careers | ~25-38L est. | 4K | Y~ | Hyderabad |
| 202 | Zoho | zoho.com/careers | ~8-20L | 15K | N | Chennai (low pay) |
| 203 | Freshworks (Workday roles) | freshworks.com/company/careers | ~14-25L | 5K | N | Chennai/Bangalore |
| 204 | ShareChat (also Ashby) | sharechat.com/careers | SDE1 ~34L | 1.5K | Y | Bangalore |
| 205 | Sarvam AI (custom too) | sarvam.ai/careers | ~40-84L | 150 | Y, <500 | India-native LLM |

---

## Section 7 — Priority Companies for Daily Scanning

**Top 30 to prioritize** (high salary + confirmed India hiring + reliable ATS):

1. Google, Meta, Amazon, Microsoft, Apple, Uber, LinkedIn, Atlassian, Netflix, Nvidia
2. Databricks, Confluent, Rubrik, SentinelOne, Elastic, HashiCorp, Intuit, Datadog, Cloudflare, New Relic
3. Stripe, Airbnb, Coinbase, DoorDash, Rippling, GitLab, Vercel, Deel, Twilio, MongoDB
4. Bloomberg, Goldman Sachs, DE Shaw, Tower Research, Graviton, WorldQuant, IMC, Optiver, Quadeye, Point72
5. Zepto, PhonePe, Dream11, ShareChat, CRED, Meesho, Razorpay, Sarvam AI, Krutrim, Rippling

---

## Section 8 — Verification TODOs

Slugs marked with `(verify)` in the research were inferred from ATS naming conventions and need a one-time script pass:

```bash
# Verify Greenhouse slugs
for slug in razorpaysoftwareprivatelimited stripe coinbase doordashusa twitch gitlab dropbox cloudflare twilio mongodb; do
  curl -sf "https://boards-api.greenhouse.io/v1/boards/$slug/jobs" > /dev/null && echo "OK: $slug" || echo "FAIL: $slug"
done

# Verify Lever slugs
for slug in meesho palantir mistral delhivery urbancompany olaelectric blackbuck pharmeasy nobroker ofbusiness; do
  curl -sf "https://api.lever.co/v0/postings/$slug?mode=json" > /dev/null && echo "OK: $slug" || echo "FAIL: $slug"
done

# Verify Ashby slugs
for slug in cred rippling notion linear ramp deel reddit perplexity openai cohere elevenlabs; do
  curl -sf "https://api.ashbyhq.com/posting-api/job-board/$slug" > /dev/null && echo "OK: $slug" || echo "FAIL: $slug"
done
```

---

## Section 9 — Summary Stats

- **Total companies:** 305
- **By ATS:** Greenhouse 92 | Lever 19 | Ashby 39 | SmartRecruiters 2 | Workday 40 | Own/Custom 113
- **Salary flag distribution:** Y = ~80 | Y~ = ~110 | ~ = ~60 | H = ~35 | N = ~20
- **Companies clearing 30 LPA at 0-2 YOE (verified):** ~110
- **Companies at 30+ LPA only at SDE2/1-3 YOE:** ~110
- **Under 500 employees (kept for high comp / remote / AI):** ~32

## Section 10 — Excluded Categories (Do Not Add)

- Service companies (TCS, Infosys, Wipro, HCL, Cognizant, Accenture, Capgemini) — below 30 LPA at 0-3 YOE
- Consulting firms with tech arms (McKinsey Digital, BCG Gamma) — different hiring pipeline
- Pure consulting/analytics without SWE tracks (Mu Sigma, LatentView, Tredence — below band)
- Companies with primary hiring outside India (Jane Street, most frontier AI startups)

## Section 11 — Notes and Caveats

1. Salary numbers are median total comp (base + bonus + annualized RSU) from Levels.fyi India-specific entries where available, else Glassdoor/6figr. Base-only figures are typically 50-65% of TC shown.

2. Workday tenant subdomains vary — some companies use `wd1`, others `wd3` or `wd5`. The scraper should try multiple subdomains or discover via careers page redirect.

3. Some companies appear on multiple ATS platforms (e.g., ShareChat has both Ashby and own site; OpenAI has both Ashby and Greenhouse). Prefer the ATS with the freshest data (usually the primary hiring platform).

4. India headcount vs global headcount: Wells Fargo has 40K India employees but ~200K globally. The employee count column shows the number relevant for context (India headcount for Indian-major offices, global for smaller India presence).

5. HFT / quant firms with under-500 global headcount are still included because they hire aggressively in India at very high comp bands.

6. AI startups under 500 employees are included as `H` flags because they pay in USD (equivalent to 1-3 Cr INR) and hire remote from India selectively.

---

## Section 12 — Additional Companies (206-305)

### 12a — Greenhouse (extended)

| # | Company | Slug | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|------|------------------------|-----------|------|-------|
| 206 | HubSpot | `hubspot` | ~30-45L | 7K | Y | Hyderabad/Bangalore |
| 207 | Snap | `snap` | ~35-50L | 6K | Y | Bangalore |
| 208 | Asana | `asana` | ~30-50L | 2K | Y | India remote roles |
| 209 | Monday.com | `mondaydotcom` | ~30-45L | 2.5K | Y | Bangalore |
| 210 | Duolingo | `duolingo` | US mostly ~$180-250K | 1.5K | H | No India eng office |
| 211 | Coursera | `coursera` | ~25-40L | 1.5K | Y~ | Bangalore |
| 212 | Udemy | `udemy` | ~25-40L | 1.5K | Y~ | Bangalore |
| 213 | Box | `box` | ~25-40L | 3K | Y~ | Bangalore |
| 214 | Nutanix | `nutanix` | ~25-40L | 7K | Y~ | Bangalore/Hyderabad |
| 215 | Pure Storage | `purestorage` | ~30-45L | 5K | Y | Bangalore |
| 216 | Dynatrace | `dynatrace` | ~30-45L | 4K | Y | Bangalore |
| 217 | LogicMonitor | `logicmonitor` | ~25-40L | 1.5K | Y~ | Mumbai/Pune |
| 218 | Sumo Logic | `sumologic` | ~25-35L | 1K | Y~ | Bangalore |
| 219 | Veeva Systems | `veeva` | ~25-40L | 7K | Y~ | Hyderabad/Bangalore |
| 220 | Affirm | `affirm` | ~35-50L | 2.5K | Y | India remote |
| 221 | Adyen | `adyen` | ~35-55L | 5K | Y | Bangalore/Mumbai |
| 222 | Wise | `wise` | ~40-60L | 4K | Y | Hyderabad |
| 223 | Revolut | `revolut` | ~30-50L | 8K | Y | Bangalore |
| 224 | Klarna | `klarna` | ~35-55L | 5K | Y | India remote |
| 225 | Canva | `canva` | ~40-60L | 4K | Y | Bangalore |
| 226 | Discord | `discord` | US mostly | 600 | H, <500 | Limited India |
| 227 | Zendesk | `zendesk` | ~25-40L | 7K | Y~ | Bangalore/Pune |
| 228 | Cars24 | `cars24` | ~20-35L | 3K | Y~ | Gurgaon |
| 229 | Nium | `nium` | ~25-40L | 1.5K | Y~ | Bangalore |
| 230 | Block (Square) | `block-inc` | ~35-55L | 8K | Y | Bangalore/Hyderabad |
| 231 | Plaid | `plaid` | US mostly | 1K | H | Very limited India |
| 232 | Checkout.com | `checkout` | ~35-50L | 2K | Y | Bangalore |
| 233 | Robinhood | `robinhood` | US mostly | 3K | H | No India SWE |
| 234 | Mimecast | `mimecast` | ~25-35L | 2K | Y~ | Bangalore |
| 235 | Qualys | `qualys` | ~25-35L | 2K | Y~ | Pune/Bangalore |
| 236 | Netskope | `netskope` | ~30-45L | 2.5K | Y | Bangalore |
| 237 | Druva | `druva` | ~25-40L | 1.5K | Y~ | Pune |
| 238 | Samsara | `samsara` | ~30-45L | 2.5K | Y | Bangalore (IoT/fleet) |
| 239 | Clari | `clari` | ~30-45L | 1K | Y | Bangalore |
| 240 | Highspot | `highspot` | ~30-45L | 1.5K | Y | Hyderabad |

### 12b — Lever (extended)

| # | Company | Slug | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|------|------------------------|-----------|------|-------|
| 241 | Angel One | `angelbroking` | ~20-35L | 2K | Y~ | Mumbai |
| 242 | Curefit (Cult.fit) | `curefit` | ~15-30L | 1.5K | ~ | Bangalore |
| 243 | BharatPe | `bharatpe` | ~20-40L | 2K | Y~ | Delhi/Bangalore |
| 244 | Unacademy | `unacademy` | ~12-25L | 2.5K | N | Bangalore |
| 245 | Vedantu | `vedantu` | ~10-22L | 1.5K | N | Bangalore |
| 246 | Fibe (EarlySalary) | `fibe` | ~20-35L | 600 | Y~ | Pune |
| 247 | KreditBee | `kreditbee` | ~18-30L | 1K | ~ | Bangalore |
| 248 | Practo | `practo` | ~15-25L | 1K | ~ | Bangalore |

### 12c — Ashby (extended)

| # | Company | Slug | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|------|------------------------|-----------|------|-------|
| 249 | Spinny | `spinny` | ~20-35L | 2K | Y~ | Gurgaon |
| 250 | Cashfree Payments | `cashfree` | ~20-35L | 1K | Y~ | Bangalore |
| 251 | OneCard (FPL) | `fpltechnologies` | ~25-40L | 1K | Y~ | Pune |
| 252 | Acko Insurance | `acko` | ~25-40L | 1.5K | Y~ | Bangalore |
| 253 | Plum Benefits | `plum` | ~25-40L | 400 | Y~, <500 | Bangalore |
| 254 | Simpl (Axio) | `simpl` | ~20-35L | 600 | Y~ | Bangalore |

### 12d — Workday (extended)

| # | Company | Workday URL / Tenant | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|-------|------------------------|-----------|------|-------|
| 255 | Snowflake | snowflake.wd5.myworkdayjobs.com | ~35-55L | 7K | Y | Bangalore |
| 256 | DocuSign | docusign.wd1.myworkdayjobs.com | ~25-35L | 7K | Y~ | Hyderabad |
| 257 | ZoomInfo | zoominfo.wd1.myworkdayjobs.com | ~25-40L | 3K | Y~ | Bangalore/Hyderabad |
| 258 | Fortinet | fortinet.wd3.myworkdayjobs.com | ~25-35L | 10K | Y~ | Bangalore |
| 259 | F5 Networks | f5.wd5.myworkdayjobs.com | ~25-35L | 7K | Y~ | Hyderabad |
| 260 | Informatica | informatica.wd1.myworkdayjobs.com | ~20-35L | 5K | Y~ | Bangalore |
| 261 | Siemens Digital | siemens.wd3.myworkdayjobs.com | ~20-35L | 25K India | Y~ | Bangalore/Pune |
| 262 | Commvault | commvault.wd1.myworkdayjobs.com | ~20-30L | 3K | ~ | Bangalore/Hyderabad |
| 263 | Teradata | teradata.wd3.myworkdayjobs.com | ~20-30L | 9K | ~ | Hyderabad/Pune |

### 12e — Custom / Proprietary ATS (extended)

| # | Company | Careers URL | India Salary (0-3 YOE) | Employees | Flag | Notes |
|---|---------|-------------|------------------------|-----------|------|-------|
| 264 | ARM Holdings | arm.com/careers | ~30-45L | 7K | Y | Bangalore (VLSI/Platform SWE) |
| 265 | Cadence Design Systems | cadence.com/content/.../careers.html | ~25-40L | 10K | Y~ | Bangalore/Noida |
| 266 | Synopsys | synopsys.com/company/careers.html | ~25-40L | 20K | Y~ | Bangalore/Hyderabad |
| 267 | Marvell Technology | marvell.com/careers | ~30-50L | 6K | Y | Bangalore |
| 268 | Micron Technology | micron.com/careers | ~25-40L | 40K | Y~ | Hyderabad |
| 269 | Western Digital | jobs.westerndigital.com | ~20-30L | 12K | ~ | Bangalore/Hyderabad |
| 270 | Applied Materials | amat.com/en_US/careers.html | ~25-35L | 35K | Y~ | Bangalore |
| 271 | Texas Instruments | ti.com/careers | ~25-35L | 30K | Y~ | Bangalore/Hyderabad |
| 272 | Analog Devices | analog.com/careers | ~25-35L | 25K | Y~ | Bangalore |
| 273 | Lam Research | lamresearch.com/careers | ~30-45L | 15K | Y | Bangalore |
| 274 | Bosch Global Software (BGSW) | bosch-softwaretechnologies.com/careers | ~15-30L | 30K | ~ | Bangalore |
| 275 | Tata Elxsi | tataelxsi.com/careers | ~12-25L | 12K | ~ | Bangalore/Trivandrum |
| 276 | KPIT Technologies | kpit.com/careers | ~12-25L | 15K | ~ | Pune/Bangalore |
| 277 | L&T Technology Services (LTTS) | ltts.com/careers | ~15-25L | 20K | ~ | Vadodara/Mysore |
| 278 | Continental Automotive | continental.com/careers | ~15-25L | 10K India | ~ | Bangalore/Pune |
| 279 | Info Edge (Naukri) | infoedge.in/careers | ~15-30L | 5K | Y~ | Noida/Bangalore |
| 280 | SIG (Susquehanna International) | sig.com/careers | ~40-60L | 3K | Y | Hyderabad |
| 281 | Virtu Financial | virtu.com/careers | ~35-55L | 1.2K | Y | Mumbai |
| 282 | Five Rings Capital | fiverings.com/careers | Very high comp | 700 | Y | Mumbai HFT |
| 283 | Qube Research & Technologies | qube-rt.com/careers | ~40-60L | 500 | Y | Bangalore/Mumbai |
| 284 | Pinterest | pinterestcareers.com | ~35-50L | 4K | Y | Bangalore |
| 285 | Zoom Video | careers.zoom.us | ~25-40L | 8K | Y~ | Bangalore/Hyderabad |
| 286 | NetApp | netapp.com/careers | ~20-35L | 23K | Y~ | Bangalore/Hyderabad |
| 287 | Paytm (One97) | paytm.com/careers | SDE1 ~12-25L | 10K | ~ | Noida/Bangalore |
| 288 | Myntra | myntra.com/careers | SDE1 ~22-35L | 3K | Y~ | Bangalore (Flipkart subsidiary) |
| 289 | Lenskart | lenskart.com/careers | ~20-35L | 2K | Y~ | Gurgaon/Bangalore |
| 290 | OYO Rooms | oyorooms.com/careers | ~15-28L | 10K | ~ | Gurgaon |
| 291 | ICICI Bank Tech | icicicareers.com | ~15-28L | 100K India | ~ | Mumbai/Hyderabad |
| 292 | HDFC Bank Tech | hdfcbank.com/careers | ~15-28L | 180K India | ~ | Mumbai/Pune |
| 293 | SolarWinds | solarwinds.com/careers | ~20-35L | 3K | Y~ | Hyderabad/Bangalore |
| 294 | CoinSwitch | coinswitch.co/careers | ~25-40L | 600 | Y~ | Bangalore |
| 295 | Zeta (Directi) | zeta.tech/careers | ~25-40L | 1.5K | Y~ | Bangalore |
| 296 | Axis Bank Tech | axisbank.com/careers | ~15-25L | 70K India | ~ | Mumbai/Bangalore |
| 297 | Kotak Mahindra Bank | kotak.com/careers | ~15-25L | 50K | ~ | Mumbai |
| 298 | Thought Machine | thoughtmachine.net/careers | ~30-45L | 1K | Y | Bangalore (core banking infra) |
| 299 | Physics Wallah (PW) | pw.live/careers | ~12-25L | 2K | N | Noida |
| 300 | IndusInd Bank | indusind.com/careers | ~12-22L | 30K | N | Mumbai |
| 301 | CoinDCX | coindcx.com/careers | ~20-35L | 600 | Y~ | Mumbai |
| 302 | Gojek India | gotoindia.com/careers | ~20-35L | 2K India | Y~ | Bangalore |
| 303 | Amadeus IT | amadeus.com/careers | ~20-30L | 20K | ~ | Bengaluru (travel tech) |
| 304 | FIS Global | careers.fisglobal.com | ~15-28L | 65K | ~ | Bangalore/Chennai |
| 305 | Samsung SDS | samsungsds.com/global/careers | ~20-30L | 10K | ~ | Bangalore |
