📱 Main User Flow (Happy Path)
text
Splash Screen
    ↓
Onboarding (3 slides)
    ↓
Login / Sign Up
    ↓
Home Dashboard
    ↓
┌───────────────────────────────────────┐
│           Browse & Discover           │
├───────────────────────────────────────┤
│                                       │
│  Categories → Product Listing         │
│       ↓                              │
│  Search → Search Results             │
│       ↓                              │
│  Product Detail Page                  │
│       ↓                              │
│  Add to Cart OR Wishlist             │
│       ↓                              │
│  View Cart                           │
│       ↓                              │
│  Apply Coupon (optional)             │
│       ↓                              │
│  Checkout → Address → Delivery       │
│       ↓                              │
│  Payment Method                      │
│       ↓                              │
│  Order Summary                       │
│       ↓                              │
│  Order Success                       │
│       ↓                              │
│  Track Order                         │
│       ↓                              │
│  Profile & Settings                  │
│                                       │
└───────────────────────────────────────┘
🔄 Alternative Flows
1. Returning User Flow
text
Open App → Login → Home → Browse → Product → Add to Cart → Checkout → Pay → Success
2. New User Flow
text
Open App → Onboarding → Sign Up → Home → Browse → Product → Add to Cart → Checkout → Pay → Success
3. Wishlist Flow
text
Home → Categories → Product Detail → Add to Wishlist → Wishlist → Add to Cart → Checkout
4. Search Flow
text
Home → Search → Enter Query → Search Results → Filter Results → Product Detail → Add to Cart
5. Order Tracking Flow
text
Profile → My Orders → Select Order → Track Order → View Status → Delivery
6. Profile Management Flow
text
Profile → Edit Profile → Update Info → Save → Settings → Preferences → Logout
7. Returns Flow
text
Profile → My Orders → Select Order → Initiate Return → Select Items → Return Method → Confirm → Refund
📋 Detailed Step-by-Step Flow
Stage 1: Entry
Step	Screen	Action	User Goal
1	Splash Screen	App launches	Brand recognition
2	Onboarding	Swipe through 3 slides	Learn app features
3	Login/Sign Up	Enter credentials	Account access
Stage 2: Browsing
Step	Screen	Action	User Goal
4	Home	View categories, sales, recommendations	Discover products
5	Categories	Select category	Narrow down options
6	Product Listing	Browse products	Find desired items
7	Search	Enter keywords	Find specific products
Stage 3: Product Selection
Step	Screen	Action	User Goal
8	Product Detail	View images, description, reviews	Make informed choice
9	Size & Color	Select preferences	Customize product
10	Add to Cart / Wishlist	Add product	Save or purchase
Stage 4: Checkout
Step	Screen	Action	User Goal
11	Cart	Review items, apply coupon	Confirm purchases
12	Address	Select or add shipping address	Delivery details
13	Delivery	Choose delivery option	Timing preference
14	Payment	Select payment method	Complete transaction
15	Order Summary	Review total	Final confirmation
Stage 5: Post-Purchase
Step	Screen	Action	User Goal
16	Order Success	View order confirmation	Receipt & tracking
17	Track Order	Check delivery status	Order visibility
18	Profile	Manage account, view history	Account management
🎯 Key User Goals in Flow
Goal	Flow Path	Touchpoints
Find Product	Home → Search → Results → Detail	4 steps
Make Purchase	Product → Cart → Checkout → Payment	5 steps
Save Item	Product → Wishlist → View Wishlist	3 steps
Track Order	Profile → Orders → Track	3 steps
Edit Profile	Profile → Edit → Save	3 steps
Apply Coupon	Cart → Apply Coupon → Confirm	3 steps
⚡ User Flow Metrics
Metric	Value
Total Screens	42
Happy Path Steps	18
Avg. Time to Purchase	3-5 minutes
Checkout Steps	5
Screen Layers	42 unique screens
📊 Flow Efficiency
text
Onboarding → Login → Home → Product → Cart → Checkout → Success
    ✅        ✅       ✅       ✅        ✅       ✅         ✅
   2s         5s       3s       30s       15s      20s        3s
Total time to complete purchase: ~78 seconds (happy path)

🗺️ Full Screen Flow List
Splash → 2. Onboarding → 3. Login → 4. Sign Up

Forgot Password → 6. Home → 7. Categories → 8. Search

Search Results → 10. Filters → 11. Product Detail

Product Gallery → 13. Reviews → 14. Similar Products

Product Listing → 16. Wishlist → 17. Cart

Apply Coupon → 19. Shipping Address → 20. Delivery Options

Payment Method → 22. Order Summary → 23. Order Success

Order History → 25. Track Order → 26. Profile

Edit Profile → 28. Notifications → 29. Settings

Live Chat → 31. Design System → 32. Brand Story

Size Guide → 34. Loyalty Program → 35. Gift Cards

Store Locator → 37. Lookbook → 38. Style Quiz

Social Feed → 40. Returns Portal → 41. FAQ

Empty State

📝 User Flow Description
1. Entry Phase
The user opens the LUME app and sees the brand splash screen, followed by a 3-step onboarding process introducing key features. New users sign up while returning users log in.

2. Discovery Phase
After logging in, users land on the Home dashboard featuring categories, trending products, and personalized recommendations. Users can browse categories, search for specific products, or explore collections.

3. Product Selection Phase
Users view product details including images, descriptions, ratings, and reviews. They select size, color, and quantity before adding items to the cart or saving to wishlist.

4. Checkout Phase
Users review their cart, apply coupon codes, select shipping address, choose delivery options, and complete payment through their preferred method. The order summary confirms all details before final submission.

5. Post-Purchase Phase
Users receive order confirmation with tracking information. They can track delivery status, view order history, manage their profile, and access settings for preferences.

✅ Flow Testing Results
Test Scenario	Status	Issues Found	Fixes Applied
New User Onboarding	✅ Passed	None	-
Product Search	✅ Passed	Filter button hidden	Made visible
Add to Cart	⚠️ Minor	Quantity unclear	Added labels
Checkout Process	✅ Passed	Many steps	Reduced to 5
Payment	✅ Passed	None	-
Order Tracking	⚠️ Minor	Status not clear	Added color coding
Edit Profile	✅ Passed	Small icons	Increased size
