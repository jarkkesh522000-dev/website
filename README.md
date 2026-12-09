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
    <title>Menu | Kongu Virundhu</title>
    <link rel="stylesheet" href="style.css">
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
            <h2 class="section-heading">Our Special Menu (12 Delicacies)</h2>
        </div>

        <section class="menu-grid">
            <!-- 1. Tamil Food -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1630383249896-424e482df921?auto=format&fit=crop&w=600&q=80" alt="Madurai Kari Dosa">
                <div class="menu-details">
                    <div>
                        <span class="badge-tamil">Tamil Special</span>
                        <div class="menu-header">
                            <h3>1. Madurai Kari Dosa</h3>
                            <span class="price">₹180</span>
                        </div>
                        <p>Thick, fluffy dosa layered with spiced minced mutton masala and roasted with pure gingelly oil.</p>
                    </div>
                </div>
            </div>

            <!-- 2. Tamil Food -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?auto=format&fit=crop&w=600&q=80" alt="Mallipoo Idli & Sambar">
                <div class="menu-details">
                    <div>
                        <span class="badge-tamil">Tamil Special</span>
                        <div class="menu-header">
                            <h3>2. Mallipoo Idli &amp; Tiffin Sambar</h3>
                            <span class="price">₹80</span>
                        </div>
                        <p>Steamed jasmine-soft rice cakes served with arachuvitta sambar and three freshly ground chutneys.</p>
                    </div>
                </div>
            </div>

            <!-- 3. Tamil Food -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=600&q=80" alt="Chettinad Pepper Chicken">
                <div class="menu-details">
                    <div>
                        <span class="badge-tamil">Tamil Special</span>
                        <div class="menu-header">
                            <h3>3. Chettinad Kozhi Varuval</h3>
                            <span class="price">₹240</span>
                        </div>
                        <p>Country chicken slow-roasted with black peppercorns, kalpasi, fennel seeds, and curry leaves.</p>
                    </div>
                </div>
            </div>

            <!-- 4. Tamil Food -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1606491956689-2ea866880c84?auto=format&fit=crop&w=600&q=80" alt="Ven Pongal & Medu Vada">
                <div class="menu-details">
                    <div>
                        <span class="badge-tamil">Tamil Special</span>
                        <div class="menu-header">
                            <h3>4. Ghee Ven Pongal &amp; Vada</h3>
                            <span class="price">₹110</span>
                        </div>
                        <p>Creamy rice and moong dal tempered with cashews, cumin, and ghee, paired with a crispy urad vada.</p>
                    </div>
                </div>
            </div>

            <!-- 5. Tamil Food -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=600&q=80" alt="Kothu Parotta">
                <div class="menu-details">
                    <div>
                        <span class="badge-tamil">Tamil Special</span>
                        <div class="menu-header">
                            <h3>5. Virudhunagar Kothu Parotta</h3>
                            <span class="price">₹160</span>
                        </div>
                        <p>Flaky layered parottas minced on a hot iron tawa with spicy salna gravy, onions, and herbs.</p>
                    </div>
                </div>
            </div>

            <!-- 6. Tamil Food -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?auto=format&fit=crop&w=600&q=80" alt="Kumbakonam Degree Coffee">
                <div class="menu-details">
                    <div>
                        <span class="badge-tamil">Tamil Special</span>
                        <div class="menu-header">
                            <h3>6. Kumbakonam Degree Coffee</h3>
                            <span class="price">₹60</span>
                        </div>
                        <p>Traditional brass-davara frothy filter coffee brewed from freshly roasted Chikmagalur peaberry beans.</p>
                    </div>
                </div>
            </div>

            <!-- 7 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1563379091339-03b21ab4a4f8?auto=format&fit=crop&w=600&q=80" alt="Ambur Dum Biryani">
                <div class="menu-details">
                    <div>
                        <div class="menu-header">
                            <h3>7. Seeraga Samba Mutton Biryani</h3>
                            <span class="price">₹290</span>
                        </div>
                        <p>Fragrant short-grain seeraga samba rice cooked on dum with tender mutton, brinjal gravy, and raita.</p>
                    </div>
                </div>
            </div>

            <!-- 8 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?auto=format&fit=crop&w=600&q=80" alt="Paniyaram">
                <div class="menu-details">
                    <div>
                        <div class="menu-header">
                            <h3>8. Kuzhi Paniyaram (6 Pcs)</h3>
                            <span class="price">₹95</span>
                        </div>
                        <p>Golden pan-fried fermented rice dumplings tempered with mustard, green chilies, and shallots.</p>
                    </div>
                </div>
            </div>

            <!-- 9 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1585937421612-70a008356fbe?auto=format&fit=crop&w=600&q=80" alt="Paneer Butter Masala">
                <div class="menu-details">
                    <div>
                        <div class="menu-header">
                            <h3>9. Paneer Butter Masala</h3>
                            <span class="price">₹210</span>
                        </div>
                        <p>Soft cottage cheese cubes simmered in a rich, velvety tomato and cashew nut gravy.</p>
                    </div>
                </div>
            </div>

            <!-- 10 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?auto=format&fit=crop&w=600&q=80" alt="Garlic Naan">
                <div class="menu-details">
                    <div>
                        <div class="menu-header">
                            <h3>10. Tandoori Garlic Naan</h3>
                            <span class="price">₹70</span>
                        </div>
                        <p>Leavened flatbread baked in a clay tandoor oven and brushed with roasted garlic butter.</p>
                    </div>
                </div>
            </div>

            <!-- 11 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1546833999-b9f581a1996d?auto=format&fit=crop&w=600&q=80" alt="Full South Indian Meals">
                <div class="menu-details">
                    <div>
                        <div class="menu-header">
                            <h3>11. Royal Banana Leaf Meals</h3>
                            <span class="price">₹220</span>
                        </div>
                        <p>Steamed rice served with sambar, vatha kuzhambu, rasam, kootu, poriyal, appalam, and buttermilk.</p>
                    </div>
                </div>
            </div>

            <!-- 12 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1571115177098-24ec42ed204d?auto=format&fit=crop&w=600&q=80" alt="Elaneer Payasam">
                <div class="menu-details">
                    <div>
                        <div class="menu-header">
                            <h3>12. Elaneer Payasam</h3>
                            <span class="price">₹130</span>
                        </div>
                        <p>Chilled tender coconut pudding infused with cardamom, condensed milk, and roasted cashews.</p>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Kongu Virundhu Restaurant. Designed and Developed by <span>[Your Name Here]</span></p>
    </footer>

</body>
</html>
# OUTPUT:
<img width="1385" height="873" alt="Screenshot 2026-12-09 203637" src="https://github.com/user-attachments/assets/f4752f82-fdbd-4b70-807a-8b1647d35d4a" />
<img width="932" height="692" alt="Screenshot 2026-12-09 203645" src="https://github.com/user-attachments/assets/703b312f-6a07-42c2-960f-4c64620b05ce" />
<img width="897" height="786" alt="Screenshot 2026-12-09 203652" src="https://github.com/user-attachments/assets/c7bfe58e-2984-46b9-89e2-56b0c668e8fc" />
<img width="857" height="645" alt="Screenshot 2026-12-09 203700" src="https://github.com/user-attachments/assets/23c64688-7d0a-435a-8c3e-c29f82322e90" />
<img width="962" height="882" alt="Screenshot 2026-12-09 203719" src="https://github.com/user-attachments/assets/34abe5e3-5615-4b22-ade7-30c629ee2961" />
<img width="872" height="882" alt="Screenshot 2026-12-09 203728" src="https://github.com/user-attachments/assets/fe69bea3-2a5f-4845-bea3-0bfcb00190b4" />






# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
