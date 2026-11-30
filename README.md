Build a mobile-first web app prototype called "LastBite" for Universidad del Desarrollo (UDD), Santiago, Chile. It must look and work like a real phone app (max width ~430px, centered on desktop). All data is sample data stored in the browser (localStorage) so the demo works without a backend. UI language: English. Currency: Chilean pesos (CLP, format "CLP 3.000").

CONCEPT
From 5 pm, campus cafeterias and casinos pack their leftover food into surprise bags. Students log in with their university account, see live how many bags each place has left, reserve a bag at 50% off and pick it up on campus. Every purchase adds a stamp to a digital stamp card; the 10th bag is free. Tagline: "Campus food after 5 pm: half the price, zero waste."

BRANDING
- Primary color: dark teal #0E4F55. Accent: saffron #F4B740. Background: warm off-white #FBFAF6. Text: #1B1B18.
- Fonts: "Space Grotesk" for headings, "Inter" for body text.
- Logo: a simple fork icon with twirled noodles (saffron noodles on a white fork) next to the word "LastBite".
- Clean, friendly, rounded cards (12px radius), no emojis as icons; use simple line icons.

SCREENS

1. Login
- LastBite logo + tagline.
- Field "University email" (must end in @udd.cl, show an error otherwise) + password + "Log in" button.
- Login is simulated: any @udd.cl email works. Show the student's first name afterwards (derive it from the email, e.g. "jule.burfeind@udd.cl" → "Jule").

2. Home: "Available tonight"
- Header: "Hi [Name]" + small stamp card progress (e.g. "7/10 stamps").
- Info banner: "Bags available from 17:00 · pick-up until 19:30".
- Filter chips (multi-select, toggle on/off): "Veggie", "Vegan", "Sweet", "Warm meal". When a filter is active, only show places and bags that match it; show "No bags match this filter" if empty.
- Toggle at the top: "List" / "Map".
- List view: one card per place, showing name, type (Cafetería or Casino), building (e.g. "Building H"), a big live counter "3 bags left" (grey "Sold out" when 0), the category tags of its bags, and the price "CLP 6.000 → CLP 3.000".
- Sort places with bags left first.

3. Campus map
- Use the uploaded UDD campus map screenshots as the visual reference/background. If that is not possible, draw a simplified top-down campus map with grey building blocks labeled with their letters (A, B, C, D, E, G, H, I, J, K1, K3, O1, O2, P, Q, R, S, V, W, X, Y), green lawns and paths.
- Place a teal pin on each building that has a cafeteria or casino. Each pin shows the number of bags left as a small saffron badge.
- Tapping a pin opens a bottom sheet with the place name, bags left and a "View bags" button that opens the place's detail screen.

4. Place detail
- Name, type, building, opening note "Pick-up 17:00–19:30".
- List of the bags available at this place. Each bag shows: category (Veggie / Vegan / Sweet / Warm meal), short description ("Surprise bag – e.g. pastries and a sandwich"), original value, discounted price (50% off), and bags left.
- "Reserve bag" button. On tap: show a confirmation sheet with the price, then "Confirm & pay" (simulated payment). Afterwards: decrease the counter by 1 everywhere in the app (list, map badge, detail), add one stamp to the stamp card, and go to "My bags".
- If the student has 9 stamps, the next reservation is free: show "This bag is FREE – your 10th stamp!" with price CLP 0, then reset the card to 0 stamps after confirming.
- Disable the button and show "Sold out" when 0 bags are left.

5. My bags
- Upcoming pick-ups: place, building, pick-up window, and a large pick-up code (e.g. "LB-4827") plus a simple QR-style square.
- Button "Mark as picked up" (moves the bag to history).
- History of past bags.
- Personal impact counter: "You saved X kg of food" (0.5 kg per bag) and "You saved CLP X" (sum of discounts).

6. Stamp card
- A visual card with 10 stamp circles in 2 rows; filled circles show the fork-with-noodles logo in saffron, empty ones are outlined.
- Text: "7 of 10 – 3 more bags until your free bag".
- Short animation when a stamp is added.

7. Cafeteria staff view (switch via a small "Staff mode" link in the profile menu)
- Choose your place from a dropdown.
- "Create tonight's bags": upload a photo of the leftovers, then the app uses AI to suggest a bag description and category (Veggie/Vegan/Sweet/Warm meal). Staff can edit it, set the number of bags and the original value, and publish. Published bags immediately appear for students.
- If real AI is not available, simulate it: after uploading a photo, show "Analyzing photo…" for 2 seconds and fill in a plausible description.

BOTTOM NAVIGATION
Home · Map · My bags · Stamp card

SAMPLE DATA (UDD Santiago pilot)
Cafeterías (snacks, pastries, sandwiches, coffee):
- Cafetería Aliservice – Building H: 2 Sweet bags, 1 Veggie bag
- Cafetería Break – Building G: 3 Sweet bags, 1 Vegan bag
- Cafetería La Vuelta – Building S: 2 Veggie bags, 1 Sweet bag
- Cafetería Coffeetime – Building C: 4 Sweet bags
- Cafetería La Ventana – Building Y: 1 Vegan bag, 1 Sweet bag
Casinos (warm meals):
- Casino Aliservice – Building H: 3 Warm meal bags, 1 Veggie bag
- Casino Plethora – Building O1: 2 Warm meal bags, 2 Vegan bags
- Casino Pura Vida – Building R: 2 Warm meal bags, 1 Veggie bag
Prices: Cafetería bags CLP 5.000 → CLP 2.500; Casino bags CLP 6.000 → CLP 3.000.
Start the demo user with 7 stamps so the free 10th bag can be shown during a live demo.
Add a hidden "Reset demo" button in the profile menu that restores all sample data.
