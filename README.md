# Ex.05 Restaurant Website
# Date:
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grand Menu | Kongu Virundhu</title>
    <link rel="stylesheet" href="style.css">
    <style>
        /* 5-Star Menu Card Presentation Styles */
        .grand-menu-wrapper {
            background: #2D0B0B url('https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=1200&q=80') center/cover;
            padding: 50px 20px;
            border-radius: 12px;
            box-shadow: inset 0 0 100px rgba(0,0,0,0.8), 0 10px 30px rgba(0,0,0,0.5);
            display: flex;
            justify-content: center;
        }

        .menu-book {
            display: flex;
            max-width: 1150px;
            width: 100%;
            background-color: #3E1010;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.6);
            border: 4px solid #B8860B;
            position: relative;
        }

        /* Center Binding Crease */
        .menu-book::after {
            content: "";
            position: absolute;
            top: 0;
            bottom: 0;
            left: 50%;
            width: 8px;
            transform: translateX(-50%);
            background: linear-gradient(to right, rgba(0,0,0,0.4), rgba(0,0,0,0.2), rgba(255,255,255,0.1), rgba(0,0,0,0.4));
            box-shadow: 0 0 10px rgba(0,0,0,0.5);
            z-index: 5;
        }

        .menu-page {
            flex: 1;
            background-color: #FDFBF7;
            border: 3px double #B8860B;
            padding: 35px 28px;
            margin: 5px;
            box-shadow: inset 0 0 40px rgba(184, 134, 11, 0.15);
            position: relative;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .page-header {
            text-align: center;
            border-bottom: 1px solid #D4AF37;
            padding-bottom: 15px;
            margin-bottom: 25px;
        }

        .gold-crest {
            font-size: 1.4rem;
            color: #B8860B;
            margin-bottom: 5px;
            letter-spacing: 3px;
        }

        .restaurant-name {
            font-family: 'Georgia', serif;
            font-size: 2rem;
            color: #5A1818;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin: 0;
            font-weight: 700;
        }

        .page-subtitle {
            font-family: 'Georgia', italic, serif;
            font-size: 0.85rem;
            color: #8B6508;
            letter-spacing: 1.5px;
            margin-top: 4px;
            text-transform: uppercase;
        }

        .menu-list {
            list-style: none;
            padding: 0;
        }

        /* Flex container for Image + Dish Details */
        .menu-dish {
            display: flex;
            align-items: flex-start;
            gap: 14px;
            margin-bottom: 20px;
        }

        .dish-thumb {
            width: 64px;
            height: 64px;
            border-radius: 50%;
            object-fit: cover;
            border: 2px solid #B8860B;
            box-shadow: 0 3px 8px rgba(0, 0, 0, 0.25);
            flex-shrink: 0;
            margin-top: 2px;
        }

        .dish-content {
            flex: 1;
        }

        .dish-header {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            font-family: 'Georgia', serif;
            margin-bottom: 4px;
        }

        .dish-title {
            font-size: 1.08rem;
            color: #4A1010;
            font-weight: bold;
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 6px;
        }

        .badge-gold {
            font-family: sans-serif;
            font-size: 0.6rem;
            background-color: #B8860B;
            color: #FFF;
            padding: 2px 6px;
            border-radius: 3px;
            text-transform: uppercase;
            letter-spacing: 0.8px;
            font-weight: bold;
        }

        .dish-dots {
            flex-grow: 1;
            border-bottom: 1px dotted #B8860B;
            margin: 0 8px;
            min-width: 15px;
        }

        .dish-price {
            font-size: 1.1rem;
            color: #B8860B;
            font-weight: bold;
        }

        .dish-description {
            font-size: 0.83rem;
            color: #555;
            font-style: italic;
            line-height: 1.4;
        }

        .page-footer {
            text-align: center;
            font-family: 'Georgia', serif;
            font-size: 0.8rem;
            color: #8B6508;
            border-top: 1px solid #D4AF37;
            padding-top: 15px;
            margin-top: 15px;
            letter-spacing: 1px;
        }

        /* Responsive */
        @media (max-width: 980px) {
            .menu-book {
                flex-direction: column;
            }
            .menu-book::after {
                display: none;
            }
            .menu-page {
                margin-bottom: 15px;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1 class="brand-title">Kongu Virundhu</h1>
        <p class="brand-tagline">Traditional South Indian &amp; Tamil Heritage Kitchen</p>
        <nav>
            <ul>
                <li><a href="index.html">HOME</a></li>
                <li><a href="menu.html" class="active">MENU</a></li>
                <li><a href="admin.html">ADMINISTRATION</a></li>
                <li><a href="contact.html">CONTACT US</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <div class="heading-wrapper">
            <h2 class="section-heading">5-Star Grand Dinner Menu</h2>
        </div>

        <div class="grand-menu-wrapper">
            <div class="menu-book">
                
                <!-- PAGE 1: TAMIL SPECIALTIES -->
                <div class="menu-page">
                    <div>
                        <div class="page-header">
                            <div class="gold-crest">❈ ⚜ ❈</div>
                            <h2 class="restaurant-name">Kongu Virundhu</h2>
                            <div class="page-subtitle">Heritage Tamil Specialties — Page I</div>
                        </div>

                        <ul class="menu-list">
                            <!-- Item 1 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1630383249896-424e482df921?auto=format&fit=crop&w=300&q=80" alt="Madurai Kari Dosa" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">1. Madurai Kari Dosa <span class="badge-gold">Tamil Special</span></span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹180</span>
                                    </div>
                                    <div class="dish-description">Thick, golden fermented tawa rice crepe layered with spiced minced mutton masala, eggs, and cold-pressed gingelly oil.</div>
                                </div>
                            </li>

                            <!-- Item 2 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?auto=format&fit=crop&w=300&q=80" alt="Mallipoo Idli & Sambar" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">2. Mallipoo Idli &amp; Sambar <span class="badge-gold">Tamil Special</span></span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹80</span>
                                    </div>
                                    <div class="dish-description">Jasmine-soft steamed rice cakes prepared on cloth, accompanied by arachuvitta tiffin sambar and fresh stone-ground chutneys.</div>
                                </div>
                            </li>

                            <!-- Item 3 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=300&q=80" alt="Chettinad Kozhi Varuval" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">3. Chettinad Kozhi Varuval <span class="badge-gold">Tamil Special</span></span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹240</span>
                                    </div>
                                    <div class="dish-description">Country chicken slow-roasted with black peppercorns, kalpasi, star anise, fennel seeds, and crisp curry leaves.</div>
                                </div>
                            </li>

                            <!-- Item 4 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1606491956689-2ea866880c84?auto=format&fit=crop&w=300&q=80" alt="Ghee Ven Pongal & Vada" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">4. Ghee Ven Pongal &amp; Vada <span class="badge-gold">Tamil Special</span></span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹110</span>
                                    </div>
                                    <div class="dish-description">Savory rice and moong lentils tempered with crushed black pepper, ginger, whole cashews, and ghee, with a crisp urad dal vada.</div>
                                </div>
                            </li>

                            <!-- Item 5 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=300&q=80" alt="Virudhunagar Kothu Parotta" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">5. Virudhunagar Kothu Parotta <span class="badge-gold">Tamil Special</span></span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹160</span>
                                    </div>
                                    <div class="dish-description">Flaky layered parotta shredded and beaten on hot iron griddle with spiced mutton salna, onion, egg, and fresh cilantro.</div>
                                </div>
                            </li>

                            <!-- Item 6 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?auto=format&fit=crop&w=300&q=80" alt="Kumbakonam Degree Coffee" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">6. Kumbakonam Degree Coffee <span class="badge-gold">Tamil Special</span></span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹60</span>
                                    </div>
                                    <div class="dish-description">Traditional brass-davara frothy filter coffee brewed from freshly roasted peaberry beans and pure farm-fresh milk.</div>
                                </div>
                            </li>
                        </ul>
                    </div>

                    <div class="page-footer">
                        <span>~ Traditional Recipes Passed Down Through Generations ~</span>
                    </div>
                </div>

                <!-- PAGE 2: SIGNATURE MAINS & DESSERTS -->
                <div class="menu-page">
                    <div>
                        <div class="page-header">
                            <div class="gold-crest">❈ ⚜ ❈</div>
                            <h2 class="restaurant-name">Kongu Virundhu</h2>
                            <div class="page-subtitle">Signature Specialties — Page II</div>
                        </div>

                        <ul class="menu-list">
                            <!-- Item 7 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1563379091339-03b21ab4a4f8?auto=format&fit=crop&w=300&q=80" alt="Seeraga Samba Mutton Biryani" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">7. Seeraga Samba Mutton Biryani</span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹290</span>
                                    </div>
                                    <div class="dish-description">Fragrant short-grain seeraga samba rice slow-dum cooked with tender mutton cuts, traditional spices, served with raita and brinjal salna.</div>
                                </div>
                            </li>

                            <!-- Item 8 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?auto=format&fit=crop&w=300&q=80" alt="Kuzhi Paniyaram" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">8. Kuzhi Paniyaram (6 Pcs)</span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹95</span>
                                    </div>
                                    <div class="dish-description">Golden pan-fried fermented batter dumplings tempered with mustard seeds, green chilies, shallots, served with spicy tomato chutney.</div>
                                </div>
                            </li>

                            <!-- Item 9 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1585937421612-70a008356fbe?auto=format&fit=crop&w=300&q=80" alt="Paneer Butter Masala" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">9. Paneer Butter Masala</span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹210</span>
                                    </div>
                                    <div class="dish-description">Fresh cottage cheese cubes simmered in a velvety, mildly sweet gravy of roasted tomatoes, butter, cashew paste, and fenugreek.</div>
                                </div>
                            </li>

                            <!-- Item 10 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?auto=format&fit=crop&w=300&q=80" alt="Tandoori Garlic Naan" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">10. Tandoori Garlic Naan</span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹70</span>
                                    </div>
                                    <div class="dish-description">Hand-stretched leavened flatbread baked in traditional clay tandoor, topped with minced garlic, coriander, and melted butter.</div>
                                </div>
                            </li>

                            <!-- Item 11 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1546833999-b9f581a1996d?auto=format&fit=crop&w=300&q=80" alt="Royal Banana Leaf Meals" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">11. Royal Banana Leaf Meals</span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹220</span>
                                    </div>
                                    <div class="dish-description">Grand feast served with ponni rice, aromatic sambar, vatha kuzhambu, rasam, kootu, poriyal, appalam, curd, and sweet payasam.</div>
                                </div>
                            </li>

                            <!-- Item 12 -->
                            <li class="menu-dish">
                                <img src="https://images.unsplash.com/photo-1571115177098-24ec42ed204d?auto=format&fit=crop&w=300&q=80" alt="Elaneer Payasam" class="dish-thumb">
                                <div class="dish-content">
                                    <div class="dish-header">
                                        <span class="dish-title">12. Elaneer Payasam</span>
                                        <span class="dish-dots"></span>
                                        <span class="dish-price">₹130</span>
                                    </div>
                                    <div class="dish-description">Chilled dessert of tender coconut water and scrapings reduced with sweetened milk, cardamom, and roasted cashews.</div>
                                </div>
                            </li>
                        </ul>
                    </div>

                    <div class="page-footer">
                        <span>~ Executive Chef Karthikeyan • All Prices Exclusive of Taxes ~</span>
                    </div>
                </div>

            </div>
        </div>
    </main>

    <footer>
        <p>&copy; 2026 Kongu Virundhu Restaurant. Designed and Developed by <span>[Your Name Here]</span></p>
    </footer>

</body>
</html>
# OUTPUT:
<img width="1917" height="897" alt="Screenshot 2026-12-09 205144" src="https://github.com/user-attachments/assets/898f844b-468f-49c3-b849-14ffb3f9f983" />
<img width="1900" height="963" alt="Screenshot 2026-12-09 205205" src="https://github.com/user-attachments/assets/d0b59822-3e7d-4064-bba2-a083c499b39f" />


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
