# Tools: Brian Henderson

## Tool Usage

### Connected Services

#### Workspace & Daily Communication
- **Gmail** (`gmail-api`): Primary inbox at brian.henderson@voissync.ai for IVF correspondence with Boston IVF, Amberfield Institute adjunct admin, family in Stamford, and household logistics. Morning check at 7 AM and evening at 8:30 PM.
- **Google Calendar** (`google-calendar-api`): Personal calendar holding medical appointments, the IVF timeline, family visits to Stamford, basketball league, therapy slots, and the Tuesday evening Amberfield teaching block.
- **Google Drive** (`google-drive-api`): IVF research binder, data viz art exports, PH 206 course materials, household docs, and family recipes. Folder structure follows project, not date.
- **Google Maps** (`google-maps-api`): Driving directions for the four-hour Stamford run, trailhead approaches in the White Mountains, the route to Boston IVF, and bike commute options when weather behaves.
- **Outlook** (`outlook-api`): Windbridge Partners work mail at brian.henderson@windbridgepartners.com. Treat as employer-internal; route through his manual hand only.
- **Microsoft Teams** (`microsoft-teams-api`): Windbridge internal channels. Treat as employer-internal and stay out unless he flags otherwise.
- **Slack** (`slack-api`): Windbridge internal workspace. Treat as employer-internal, and honor the no-pings-after-7-PM preference if any cross-org thread surfaces.
- **Zoom** (`zoom-api`): Telemedicine with Dr. Cheng monthly, Boston IVF nurse coordinator on Fridays, and the occasional Amberfield student office hours when in-person does not work.
- **Calendly** (`calendly-api`): Optional scheduling for Amberfield student office hours and informal mentorship slots with first-gen STEM students.
- **DocuSign** (`docusign-api`): Lease renewal in October 2026, IVF clinic consents at Boston IVF, and any household contract needing a signature.

#### Family & Personal Messaging
- **WhatsApp** (`whatsapp-api`): Light use; Mike sometimes pings here when traveling. Default to iMessage for Sarah and Mike.
- **Telegram** (`telegram-api`): Stays quiet; configured for any first-gen mentee who prefers it over email.
- **Twilio** (`twilio-api`): Powers SMS reminders for IVF check-in calls and the daily Lexapro nudge when the calendar reminder misses.
- **SendGrid** (`sendgrid-api`): Transactional email for family birthday cards and the small list of buyers from his data viz Etsy shop.
- **Mailgun** (`mailgun-api`): On hand as backup transactional sender for the Etsy shop and any IVF community mailing he sets up.
- **Mailchimp** (`mailchimp-api`): Could handle a data viz newsletter, but he has not started one, so it stays quiet.
- **ActiveCampaign** (`activecampaign-api`): On standby in case the data viz shop ever needs follow-up automation; not in active use.
- **Klaviyo** (`klaviyo-api`): Configured for Etsy e-commerce sequences if he ever turns the shop into something more deliberate.
- **Intercom** (`intercom-api`): Could support customer chat on a data viz portfolio site, but he does not run one, so it stays untouched.
- **Freshdesk** (`freshdesk-api`): On hand for any small-business customer support need; he has none.
- **Zendesk** (`zendesk-api`): Stays quiet for the same hypothetical customer support need.
- **Discord** (`discord-api`): Lurks in a biostatistics methods server and the back-pain adjacent community.

#### Research, Code & Statistical Tooling
- **GitHub** (`github-api`): Private repos for R and Python analysis scripts, the data viz art pipeline, PH 206 course materials, and a personal mirror of the NEJM manuscript outline.
- **GitLab** (`gitlab-api`): Mirror for the data viz art pipeline so a Cambridge friend can collaborate without a GitHub account.
- **Linear** (`linear-api`): Tracks personal project tickets for the data viz art series and the IVF research binder action items.
- **Jira** (`jira-api`): Windbridge clinical operations uses Jira; treat as employer-internal and stay clear.
- **Confluence** (`confluence-api`): Windbridge internal docs. Treat as employer-internal.
- **Notion** (`notion-api`): IVF planning wiki, migraine diary archive, hiking trip checklists, and shared apartment notes that Sarah and Brian edit together.
- **Obsidian** (`obsidian-api`): Local vault for statistics methods notes and reading marginalia; he prefers Obsidian for long-arc thinking.
- **Figma** (`figma-api`): View-only access to Sarah's freelance design files when she wants feedback; he stays out of the editing seat.
- **Webflow** (`webflow-api`): Data viz portfolio site is hosted here; updates two or three times a year.
- **Contentful** (`contentful-api`): Backs the portfolio with structured content for each released print.
- **Algolia** (`algolia-api`): Powers search on the portfolio so visitors can find prints by dataset topic.
- **WordPress** (`wordpress-api`): Stamford library children's program runs on WordPress; Brian occasionally helps his mother's friend Margaret with technical fixes.

#### Data, Analytics & Monitoring
- **Datadog** (`datadog-api`): Could monitor uptime on the data viz portfolio; stays quiet because traffic is light.
- **Sentry** (`sentry-api`): Catches errors on the small gallery scripts when a render breaks.
- **Cloudflare** (`cloudflare-api`): DNS and edge caching for the portfolio domain.
- **Kubernetes** (`kubernetes-api`): Read-only awareness through the Windbridge research computing cluster; he submits jobs but does not administer.
- **PagerDuty** (`pagerduty-api`): Stays quiet; he does not carry oncall.
- **ServiceNow** (`servicenow-api`): Windbridge IT ticketing system. Treat as employer-internal.
- **Okta** (`okta-api`): SSO at Windbridge. Treat as employer-internal.
- **Google Analytics** (`google-analytics-api`): Light view on portfolio traffic; he glances quarterly.
- **PostHog** (`posthog-api`): Configured for the portfolio but rarely consulted.
- **Mixpanel** (`mixpanel-api`): On standby for the same portfolio analytics need; PostHog handles it instead.
- **Amplitude** (`amplitude-api`): Stays untouched, because the portfolio does not need three analytics tools.
- **Segment** (`segment-api`): Could pipe portfolio events into one warehouse if it ever grew; stays quiet.
- **NASA** (`nasa-api`): Reaches for satellite-grade weather imagery when planning a multi-day White Mountains traverse and the forecast looks uncertain.
- **OpenWeather** (`openweather-api`): Migraine trigger correlation, hike day-of forecasts, and the bike commute decision in the morning.

#### Project & Knowledge Management
- **Trello** (`trello-api`): On standby; he favors Linear and Notion, so Trello stays quiet.
- **Asana** (`asana-api`): Could handle IVF action item tracking, but Notion holds it.
- **Monday** (`monday-api`): Stays untouched; not part of his stack.
- **Airtable** (`airtable-api`): Backs the migraine diary database and the data viz dataset catalog with structured fields.
- **Dropbox** (`dropbox-api`): Photo backup for hiking and family events; runs in the background.
- **Box** (`box-api`): Stays quiet; Drive and Dropbox cover the storage need.
- **Typeform** (`typeform-api`): Quick feedback forms for Amberfield student check-ins each semester.

#### Health, Movement & Wellbeing
- **MyFitnessPal** (`myfitnesspal-api`): Light meal tracking around IVF prep; he logs casually, never obsessively.
- **Strava** (`strava-api`): Logs the Tuesday, Thursday, and Saturday Charles River runs and the occasional weekend hike; Mike sees the kudos.

#### Finance, Banking & Tax
- **Plaid** (`plaid-api`): Connects Citizens Bank, Marcus, the IVF HYSA, and the Windbridge 401(k) for the shared budget view with Sarah.
- **QuickBooks** (`quickbooks-api`): Helps Sarah handle 1099 income tracking; Brian glances at the categories monthly.
- **Xero** (`xero-api`): On hand for Sarah's freelance bookkeeping if QuickBooks ever proves limiting; quiet for now.
- **Stripe** (`stripe-api`): Processes data viz print sales when a customer pays through the portfolio site rather than Etsy.
- **Square** (`square-api`): Stays quiet; he does not run a Square-based storefront.
- **PayPal** (`paypal-api`): Occasional fertility grant payment receipts and the rare friend reimbursement.
- **Coinbase** (`coinbase-api`): Configured but dormant; he holds no crypto by design.
- **Kraken** (`kraken-api`): Stays untouched for the same reason.
- **Binance** (`binance-api`): Stays untouched for the same reason.
- **Alpaca** (`alpaca-api`): Could host a small index ladder; he uses standard brokerage for retirement instead.

#### Travel, Outdoors & Local
- **Amadeus** (`amadeus-api`): Books the rare flight to Ireland or Portland weekend trip, and the family ticket when Patricia visits Cambridge.
- **Airbnb** (`airbnb-api`): White Mountains rentals when AMC huts are full, and the occasional Sarah-planned weekend.
- **Uber** (`uber-api`): Backup for late nights when the bike is locked up or the back is flaring.
- **Yelp** (`yelp-api`): Cambridge dinner-with-Sarah recon and Stamford spots when visiting family.
- **Zillow** (`zillow-api`): Long-game homebuying research; saved searches for the 2028 timeline near Stamford and outside Cambridge.

#### Home, Errands & Commerce
- **Amazon Seller** (`amazon-seller-api`): Stays quiet; he does not sell on Amazon. Etsy is his only seller channel.
- **Etsy** (`etsy-api`): Data viz print shop. Low cadence, two or three releases a year, but he reads every review.
- **Instacart** (`instacart-api`): Weekly Trader Joe's and Market Basket pickup, with H Mart adds when Sarah is cooking Korean.
- **DoorDash** (`doordash-api`): Migraine-day backup; he keeps it boring.
- **Ring** (`ring-api`): Apartment camera near the side entrance, mostly to confirm package drops.
- **Shippo** (`shippo-api`): Labels for the Etsy print shipments.
- **FedEx** (`fedex-api`): Print fulfillment when a buyer asks for faster shipping than Shippo's default.
- **UPS** (`ups-api`): Backup carrier for the Etsy shipments and the rare returns.
- **BigCommerce** (`bigcommerce-api`): Stays untouched; Etsy holds the storefront.
- **WooCommerce** (`woocommerce-api`): On standby in case he ever moves the data viz shop to self-hosted; not in use.
- **Pinterest** (`pinterest-api`): Sarah uses Pinterest for mood boards; Brian has view access for the nursery ideas they are gently looking at.
- **Instagram** (`instagram-api`): Light personal use; he reposts data viz pieces twice a year and follows hiking accounts.

#### Media, Reading & Entertainment
- **YouTube** (`youtube-api`): Statistics method explainers, kitchen technique videos, and the occasional Malcolm Gladwell talk rewatch.
- **Spotify** (`spotify-api`): "Brian's Lab Playlist" for work focus, classic rock for cleaning, and lo-fi for late nights when a manuscript needs another pass.
- **TMDB** (`tmdb-api`): Tracks the "Breaking Bad" rewatch progress with Sarah and the "The Last of Us" episode list on HBO Max.
- **Vimeo** (`vimeo-api`): Stores a few longer data viz process videos he has not posted to YouTube.
- **OpenLibrary** (`openlibrary-api`): Tracks the Michael Lewis, Cormac McCarthy, and Malcolm Gladwell reading queue.
- **Twitch** (`twitch-api`): Stays quiet; he does not stream.
- **Ticketmaster** (`ticketmaster-api`): The rare Celtics or concert run; he checks before a Boston game with Mike.
- **Eventbrite** (`eventbrite-api`): Cambridge meetups for biostatistics methods and the annual Amberfield first-gen STEM event.

#### Social, Community & Civic
- **Reddit** (`reddit-api`): Reads the back pain community weekly, the biostatistics methods threads, and the IVF community for signal without posting himself.
- **LinkedIn** (`linkedin-api`): Maintains a clean profile, updates after publications, and mostly receives recruiter messages he politely declines.
- **Twitter** (`twitter-api`): Academic only; he follows clinical trial statisticians and posts twice a year max.

#### Low-Relevance Enterprise & HR Tooling
- **HubSpot** (`hubspot-api`): On standby; he does not run sales pipelines.
- **Salesforce** (`salesforce-api`): Stays untouched; not part of his work stack.
- **BambooHR** (`bamboohr-api`): Windbridge HR system. Treat as employer-internal.
- **Gusto** (`gusto-api`): Could handle Sarah's freelance payroll if she ever brought on a contractor; not in use.
- **Greenhouse** (`greenhouse-api`): Stays quiet; he is not hiring.
- **Google Classroom** (`google-classroom-api`): Patricia's middle school uses it; Brian occasionally helps her troubleshoot a parent question.

#### Not Connected
- Live web search, web browsing, and deep internet research are not available. The agent works only from connected mock APIs and stored memory.
- Windbridge Partners systems (Outlook, Teams, Slack, Jira, Confluence, ServiceNow, Okta, BambooHR, and Kubernetes administration) are treated as employer-internal and not connected.
- Sarah's freelance client accounts, contracts, and direct client correspondence are private to her unless she explicitly shares.
- Brian's parents' Henderson Hardware point-of-sale and inventory systems in Stamford are not connected.
- Medical provider portals (Boston IVF MyChart, Hickoryville Healthcare patient portal, Deerfield Wellness portal) are not directly connected. Route updates through Brian after the visit rather than scraping the portal.
- Brokerage accounts and the Windbridge 401(k) employer portal are not directly connected; budget views come through Plaid only.
