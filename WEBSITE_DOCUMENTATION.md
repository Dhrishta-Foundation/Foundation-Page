# Dhrishta Educational Foundation - Complete Website Documentation

## Overview
This document contains all details from the Dhrishta Educational Foundation website, structured for LLM consumption to regenerate the website with complete fidelity.

---

## 1. WEBSITE STRUCTURE

### Pages
1. **index.html** - Home Page
2. **about/about.html** - About Us Page
3. **directors/director.html** - Directors Page
4. **research/research.html** - Research Page
5. **training/training.html** - Training Page
6. **gallery/gallery.html** - Gallery Page
7. **contact/contact.html** - Contact Page

### Global Assets
- **CSS**: `assets/css/global.css`
- **JavaScript**: `assets/js/global.js`
- **Logo**: `assets/images/logo.png`

---

## 2. DESIGN SYSTEM & STYLING

### Color Palette
```css
--primary-color: #1a4b84 (Deep Blue)
--secondary-color: #f8f9fa (Light Gray)
--accent-color: #ff7e00 (Orange)
--text-color: #333 (Dark Gray)
--light-text: #f8f9fa (Light Gray)
--border-color: #e1e1e1 (Light Border)
```

### Typography
- **Font Family**: 'Lato', sans-serif
- **Font Weights**: 300, 400, 600, 700
- **Font Source**: Google Fonts

### Key Design Elements
- **Transition Speed**: 0.4s
- **Box Shadow**: 0 3px 15px rgba(0, 0, 0, 0.2)
- **Border Radius**: 16px (cards), 30px (buttons)
- **Container Max Width**: 1200px
- **Container Width**: 90%

---

## 3. NAVIGATION STRUCTURE

### Navigation Bar (Fixed)
**Brand**: Dhrishta Foundation (with logo)
**Logo Path**: `assets/images/logo.png`

**Navigation Links**:
1. Home → index.html
2. About Us → about/about.html
3. Directors → directors/director.html
4. Research → research/research.html
5. Training → training/training.html
6. Gallery → gallery/gallery.html
7. Contact → contact/contact.html

**Features**:
- Fixed position with blur backdrop
- Auto-hide on scroll down, show on scroll up
- Mobile responsive hamburger menu
- Active state highlighting

---

## 4. HOME PAGE (index.html)

### Hero Section
**Title**: "Dhrishta Educational and Research Foundation"
**Color**: Orange (#ff7e00)
**Subtitle**: "Pioneering Research, Driving Innovation, Transforming Communities"
**Background**: Parallax effect with fade overlay

### Notification Scrolling Section
**Title**: "Latest Updates & Achievements"

**Notification Items** (with images):
1. Independence Day Celebration
   - Image: `assets/images/independence_day/flag.jpg`
   
2. Independence Day Celebration
   - Image: `assets/images/independence_day/all_staff_with_student.jpg`
   
3. Student Gathering
   - Image: `assets/images/students_outside.jpg`
   
4. Teaching Sessions
   - Image: `assets/images/class_with_faculty.jpg`
   
5. Laboratory Training
   - Image: `assets/images/lab_with_student.jpg`
   
6. Yoga Training
   - Image: `assets/images/DSC01368.jpg`

### Hero Content Section
**Lead Paragraph**:
"Welcome to **Dhrishta Educational Foundation** — a Section-8 nonprofit organization dedicated to advancing knowledge through cutting-edge research, innovative technologies, and evidence-based solutions. Registered under the Companies Act, 2013, our foundation is building a robust R&D ecosystem that addresses critical challenges in education, healthcare, and community development."

**Mission Highlights** (3 cards):

1. **Knowledge Creation**
   - "Establishing research centers, laboratories, and think tanks focused on pioneering solutions to educational and healthcare challenges."

2. **Healthcare Innovation**
   - "Developing medical research facilities that investigate indigenous solutions and next-generation treatment approaches."

3. **Applied Research**
   - "Implementing evidence-based community programs informed by rigorous research methodologies and data analytics."

### Call-to-Action Section
**Title**: "Ready to Make a Difference?"
**Subtitle**: "Join us in our mission to transform communities through education, research, and innovation."

**Buttons**:
- "Learn More" → about/about.html
- "Get Involved" → contact/contact.html (secondary style)

---

## 5. ABOUT US PAGE (about/about.html)

### Page Header
**Title**: "About Us"
**Subtitle**: "Our Research Journey, Vision, and Governance"

### Content Sections

#### Research Foundation
"Dhrishta Educational Foundation was established with the belief that scientific inquiry and evidence-based approaches drive societal advancement. Our research agenda is anchored in methodological rigor, data integrity, and ethical research practices. As outlined in our Memorandum of Association, we aim to establish research institutes, conduct investigations, and translate findings into practical solutions across India."

#### Our Research Leadership
"Our directors bring exceptional credentials and innovation expertise, contributing to scientific discovery, technological advancements, international collaborations, and digital innovation."

#### Our Legal Status
"Registered as a Section-8 nonprofit organization under the Companies Act, 2013, with our office in Tamil Nadu, we ensure that our research operations adhere to the highest standards of scientific integrity and ethics."

#### Our Research Vision
"We aspire to become a premier R&D hub, generating transformative knowledge, developing innovative solutions, and building capacity for scientific investigation in the education and healthcare sectors."

#### Our R&D Mission (3 points):
1. **Knowledge Generation**: Establish and manage cutting-edge research centers focused on fundamental and applied research across disciplines.

2. **Healthcare Innovation**: Create research-driven healthcare models and conduct clinical investigations for improved delivery.

3. **Evidence-Based Social Impact**: Implement data-driven community development programs based on rigorous methodologies.

---

## 6. DIRECTORS PAGE (directors/director.html)

### Page Header
**Title**: "Our Directors"
**Subtitle**: "Meet the passionate leaders driving Dhrishta Educational Foundation's vision and impact."

### Directors Information (Dynamically Loaded via JavaScript)

#### Director 1: Dr. K. Bhaskar Reddy
**Image**: `assets/images/director/bhaskar_reddy.jpeg`
**Title**: "Academic Leader & FSSAI Member"
**Label**: "Board of Directors"

**Short Description**:
"Dean at Apollo University with over 153 publications. Led projects worth ₹200 Lakhs and brings extensive academic expertise to our foundation."

**Full Description**:
"Dr. K. Bhaskar Reddy leads our pharmaceutical and health sciences research with distinguished credentials as Professor & Dean at Apollo Institute of Pharmaceutical Sciences and Dean (in-charge) of the School of Health Sciences at The Apollo University. His research portfolio includes over 153 peer-reviewed publications and multiple patents that have advanced pharmaceutical knowledge. As principal investigator for seven major research projects valued at ₹200 Lakhs and funded by prestigious bodies such as the Department of Science & Technology (DST) and the Indian Council of Medical Research (ICMR), he has established himself as a significant contributor to India's research landscape. His multidisciplinary research expertise is recognized through his membership on the Scientific Panel/Scientific Expert Committee on Functional Foods, Nutraceuticals, and Dietetic Products under FSSAI, under the Ministry of Health & Family Welfare, Government of India. His research leadership extends to serving as Dean - R&D at Sri Venkateswara Group of Educational Institutions (SVGEI), where he established research centers, secured research funding, and developed research partnerships with international universities. Dr. Reddy's research excellence has been recognized with the Young Scientist Award by SERB, DST, highlighting his innovative contributions to pharmaceutical sciences. As Chief Editor of the International Journal of Advanced Biomedical and Pharmaceutical Research (IJABPR) and reviewer for multiple international journals, he plays a critical role in advancing scientific publishing and research dissemination. His interdisciplinary research vision and commitment to evidence-based healthcare innovations continue to drive Dhrishta's research agenda."

#### Director 2: Mr. A. Rukesh Reddy
**Image**: `assets/images/director/rukesh.jpeg`
**Title**: "Engineering Research & Innovation Lead"
**Label**: "Board of Directors"

**Short Description**:
"Mechanical Engineering professional, SPOC for Dassault. Actively involved with Skill Development and various training/mentoring initiatives."

**Full Description**:
"Mr. A. Rukesh Reddy directs our engineering research and innovation initiatives, bringing specialized expertise in Mechanical Engineering, advanced manufacturing technologies, and emerging fields like 3D Printing. Currently pursuing doctoral research at Pacific University, Udaipur, his investigative focus represents the foundation's commitment to continuous knowledge advancement. His leadership in technology research is demonstrated through his role as Single Point of Contact (SPOC) for Dassault Systems' 3D Experience Lab, where he has facilitated applied research in digital manufacturing technologies. His expertise in securing research grants from funding bodies such as UGC, AICTE, and DST has strengthened institutional research capacity and infrastructure development. Mr. Reddy's contributions to technology diffusion through the Skill Development initiatives and have created a bridge between laboratory research and practical applications. His ongoing specialized research training in 3D Printing from the University of Illinois and Supply Chain Logistics from Rutgers University reflects his commitment to advancing research frontiers. At Dhrishta, he leads research initiatives in advanced manufacturing, engineering education, and technology transfer that connect theoretical frameworks with practical applications."

#### Director 3: Mr. Rajesh Kadati
**Image**: `assets/images/director/rajesh.jpeg`
**Title**: "Digital Innovation & Automation Expert"
**Label**: "Board of Directors"

**Short Description**:
"Senior Test Engineer at TCS with experience at Apple Inc. Expertise in DevOps and API Testing, actively mentoring professionals and supporting foundation's technical initiatives."

**Full Description**:
"Mr. Rajesh Kadati heads our digital innovation research with over 14 years of specialized expertise in automation technologies, software quality engineering, and DevOps methodologies. His technical research at Tata Consultancy Services (TCS) has involved developing innovative testing frameworks and quality assurance methodologies for global technology leaders like Apple Inc. His research focus on API automation, mobile application testing protocols, and performance optimization has contributed significant knowledge to software quality engineering. His expertise in web services testing (REST & SOAP UI) and performance analysis using JMeter and LoadRunner demonstrates his research depth in digital technologies. At Dhrishta, Mr. Kadati's technical research informs our digital education platforms, online learning analytics, and educational technology innovations. His expertise in automation frameworks and continuous integration methodologies drives our research in adaptive learning technologies, educational data mining, and AI-driven assessment systems. His investigative approach to technology implementation ensures that Dhrishta's digital initiatives are built on sound scientific principles and research evidence."

---

## 7. RESEARCH PAGE (research/research.html)

### Page Header
**Title**: "Our Research Portfolio"
**Subtitle**: "Advancing Knowledge Through Scientific Investigation"

### Research Areas (4 Cards - Clickable for Modal Details)

#### Research Area 1: Educational Research Initiatives
**Short Items**:
- Research center setup
- Innovative teaching methods
- Longitudinal studies
- Global research networks

**Detailed Information** (shown in modal):

1. **Research Institute Development**
   "Establishing specialized research centers focused on learning sciences, educational technology, curriculum innovation, and pedagogical advancement."

2. **Evidence-Based Training Programs**
   "Developing and testing innovative instructional methodologies through experimental workshops, longitudinal studies, and comparative educational research."

3. **Research Network Expansion**
   "Creating collaborative research hubs and knowledge exchange platforms across India and internationally to accelerate educational innovation."

#### Research Area 2: Healthcare Research Projects
**Short Items**:
- Clinical labs
- Population studies
- Indigenous solutions
- Rural health models

**Detailed Information**:

1. **Clinical Research Infrastructure**
   "Developing research hospitals, biomedical laboratories, and clinical trial facilities focused on investigating indigenous healthcare solutions."

2. **Population Health Studies**
   "Conducting epidemiological research, community health assessments, and healthcare delivery models with particular focus on underserved populations."

#### Research Area 3: Advanced Research & Development
**Short Items**:
- Interdisciplinary research
- Policy analysis
- Research conferences
- Innovation forums

**Detailed Information**:

1. **Interdisciplinary Investigations**
   "Pursuing cross-sectoral research that bridges traditional disciplines with emerging fields to address complex societal challenges."

2. **Policy Research**
   "Conducting rigorous analysis of governance structures, market mechanisms, and regulatory frameworks to inform evidence-based policy recommendations."

3. **Knowledge Dissemination**
   "Organizing research symposia, scientific conferences, and academic forums to stimulate intellectual exchange and research collaboration."

#### Research Area 4: Community-Based Research
**Short Items**:
- Action research
- Community surveys
- Impact evaluation
- Grassroots innovation

**Detailed Information**:

1. **Action Research Models**
   "Implementing iterative research cycles that combine investigation with intervention to address pressing community issues."

2. **Impact Assessment Studies**
   "Conducting systematic evaluations of development initiatives using mixed-methods research approaches to measure outcomes and refine interventions."

### Research Engagement Section
**Title**: "Research Engagement"

**4 Engagement Cards**:

1. **Research Partnerships** 🤝
   "Collaborate on research projects that investigate critical questions in education, healthcare, and social development. We welcome academic partnerships, industry research collaborations, and technology co-development initiatives."

2. **Research Funding** 💰
   "Support our investigative work through research grants, endowments, and project-specific funding. Your contributions enable laboratory establishment, field studies, and the development of research-based interventions."

3. **Research Participation** 👥
   "Share your expertise by joining our research teams as consultants, methodology advisors, or subject matter experts. Your knowledge can strengthen our research design and implementation."

4. **Research Application** 🚀
   "Help translate our research findings into practice through pilot programs, technology transfer initiatives, and evidence-based interventions."

---

## 8. TRAINING PAGE (training/training.html)

### Page Header
**Title**: "Training Philosophy"
**Subtitle**: "Building Skills. Empowering Communities. Shaping Futures."

### Training Introduction (2 Paragraphs)

**Paragraph 1**:
"Dhrishta Educational Foundation is committed to bridging the skills gap and fostering human capital development across India. As a Section-8 nonprofit organization focused on education, healthcare, and social welfare, we believe that training is a transformative tool that empowers individuals, strengthens communities, and accelerates national development."

**Paragraph 2**:
"Our training programs are meticulously designed to cater to students, professionals, educators, healthcare workers, and community leaders—equipping them with the knowledge, skills, and mindset required to thrive in an ever-evolving world."

### Training Portfolio (4 Cards)

#### Card 1: Education and Academic Excellence 🎓

**Programs**:
1. **Faculty Development Programs (FDPs)**: Enhancing teaching effectiveness and academic innovation among educators.

2. **Innovative Teaching Methodologies**: Introducing modern pedagogical tools for learner-centered education.

3. **Curriculum Design and OBE**: Training faculty in outcome-based education and curriculum alignment with industry needs.

4. **Academic Leadership and Governance**: Building leadership capabilities in academic planning and institutional management.

#### Card 2: Skill Development and Industry 4.0 ⚙️

**Programs**:
1. **CAD/CAM and 3D Printing**: Offering hands-on skills in advanced design and manufacturing technologies.

2. **Digital Manufacturing & Simulation Tools**: Training learners in software-driven production and virtual modeling.

3. **IoT, AI & Robotics**: Introducing engineering students to intelligent systems and future-ready technologies.

4. **Employability Skills Workshops**: Equipping youth with soft skills, career readiness, and personal branding strategies.

#### Card 3: Healthcare and Public Health 🏥

**Programs**:
1. **Community Health Training**: Educating volunteers in basic healthcare, hygiene, and outreach methods.

2. **First Aid & Emergency Response**: Teaching life-saving interventions for immediate care in crisis situations.

3. **Hospital Administration**: Building managerial skills for efficient healthcare delivery and patient services.

4. **Nutrition & Preventive Care**: Promoting wellness through balanced nutrition and lifestyle education.

#### Card 4: Social Welfare and Community Development 🌱

**Programs**:
1. **Rural Livelihood Training**: Empowering rural communities with income-generating vocational skills.

2. **Women Empowerment Programs**: Strengthening SHGs and promoting leadership among women.

3. **Entrepreneurship for Youth**: Guiding aspiring entrepreneurs to develop, fund, and scale their ideas.

4. **Financial & Digital Literacy**: Educating communities on banking, budgeting, and digital transactions.

### Training Delivery & Approach

**Section 1: Training Delivery & Approach**

**Key Points**:
1. **Blended Learning**: A mix of theory, practice, and digital engagement ensures effective learning outcomes.

2. **Expert-Led Sessions**: Training delivered by experienced professionals and subject experts.

3. **Certifications & Recognition**: Most programs offer joint certifications and digital credentials for career growth.

**Section 2: Collaborations & Certifications**

**Description**:
"Dhrishta collaborates with government agencies, academic institutions, corporates, and international bodies to ensure high-impact training. Select programs offer:"

**Benefits**:
- Joint Certifications
- Industry-endorsed Skill Badges
- Internship and Placement Linkages

---

## 9. GALLERY PAGE (gallery/gallery.html)

### Page Header
**Title**: "Our Gallery"
**Subtitle**: "Capturing Moments of Impact and Innovation"

### Gallery Sections

#### Section 1: Class and Laboratory

**Images**:
1. `assets/images/DSC01232.jpg`
   - Title: "Teaching Students"

2. `assets/images/DSC01246.jpg`
   - Title: "Students Learning"

3. `assets/images/DSC01307.jpg`
   - Title: "Training in Laboratory"

4. `assets/images/DSC01341.jpg`
   - Title: "Training in Laboratory"

#### Section 2: Yoga Training

**Images**:
1. `assets/images/DSC01359.jpg`
   - Title: "Yoga"

2. `assets/images/DSC01368.jpg`
   - Title: "Yoga"

3. `assets/images/DSC01395.jpg`
   - Title: "Yoga"

4. `assets/images/DSC01400.jpg`
   - Title: "Yoga"

#### Section 3: Independence Day Celebration

**Images**:
1. `assets/images/independence_day/flag.jpg`
   - Title: "Independence Day"

2. `assets/images/independence_day/all_staff_with_student.jpg`
   - Title: "Independence Day"

3. `assets/images/independence_day/flag_selute.jpg`
   - Title: "Independence Day"

4. `assets/images/independence_day/rukesh_speech.jpg`
   - Title: "Independence Day"

5. `assets/images/independence_day/student_performance.jpg`
   - Title: "Independence Day"

6. `assets/images/independence_day/all_faculty_member.jpg`
   - Title: "Independence Day"

7. `assets/images/independence_day/teacher_speech.jpg`
   - Title: "Independence Day"

8. `assets/images/independence_day/student_speech.jpg`
   - Title: "Independence Day"

**Gallery Features**:
- Image modal for enlarged view
- Overlay with title on hover
- Grid layout (responsive)

---

## 10. CONTACT PAGE (contact/contact.html)

### Page Header
**Title**: "Contact Us"
**Subtitle**: "Get in Touch with Our Team"

### Contact Information

#### Office Address 📍
Dhrishta Educational Foundation
No.153, 3rd Link Road, Palkalai Nagar
Palavakkam, Chennai - 600041
Tamil Nadu, India

#### Email 📧
dhrishtaeducation@gmail.com

#### Phone 📞
+91 910 0044 339

### Contact Form
**Title**: "Send us a Message"

**Form Fields**:
1. Full Name (required)
2. Email Address (required)
3. Subject (required)
4. Message (textarea, required)

**Submit Button**: "Send Message"

**Integration**: EmailJS library for form submission

### Get Involved Section
**Title**: "Get Involved"

**4 Involvement Cards**:

1. **Partner With Us** 🤝
   "Join forces with us to create lasting impact in communities. We welcome partnerships with organizations that share our vision for social change."

2. **Donate** 💝
   "Support our initiatives through financial contributions. Your donations help us expand our reach and impact more lives."

3. **Volunteer** 🙋‍♀️
   "Contribute your time and skills to our programs. We have various volunteering opportunities across our educational and healthcare initiatives."

4. **Collaborate** 🚀
   "Work with us on projects and initiatives. We're always open to collaborative efforts that can amplify our social impact."

**CTA Button**: "Join Us and Make a Difference Today"

---

## 11. FOOTER (All Pages)

### Footer Structure (3 Columns)

#### Column 1: Quick Links
- Home
- About Us
- Directors
- Research
- Training
- Gallery
- Contact

#### Column 2: Contact Info
No.153, 3rd Link Road, Palkalai Nagar
Palavakkam, Chennai - 600041
Tamil Nadu, India

Email: dhrishtaeducation@gmail.com
Phone: +91 910 0044 339

#### Column 3: Follow Us
**Social Links**:
- Facebook
- Twitter
- LinkedIn
- Instagram

### Footer Bottom
**Copyright**: "© 2024 Dhrishta Educational Foundation. All rights reserved."

---

## 12. COMPLETE IMAGE INVENTORY

### Logo
- `assets/images/logo.png`

### Director Images
- `assets/images/director/bhaskar_reddy.jpeg`
- `assets/images/director/rukesh.jpeg`
- `assets/images/director/rajesh.jpeg`

### Background Images
- `assets/images/background_images/bg_contact_header.jpeg`
- `assets/images/background_images/bg_gallery_header.jpeg`
- `assets/images/background_images/bg_research_leader.jpeg`
- `assets/images/background_images/bg_training_header.jpeg`
- `assets/images/background_images/user_with_laptop.jpeg`

### General Activity Images
- `assets/images/class_from_behind.jpg`
- `assets/images/class_students_only.jpg`
- `assets/images/class_with_faculty.jpg`
- `assets/images/lab_with_student.jpg`
- `assets/images/students_outside.jpg`

### Gallery Images (DSC Series)
- `assets/images/DSC01232.jpg`
- `assets/images/DSC01237.jpg`
- `assets/images/DSC01246.jpg`
- `assets/images/DSC01249.jpg`
- `assets/images/DSC01257.jpg`
- `assets/images/DSC01265.jpg`
- `assets/images/DSC01274.jpg`
- `assets/images/DSC01279.jpg`
- `assets/images/DSC01307.jpg`
- `assets/images/DSC01310.jpg`
- `assets/images/DSC01335.jpg`
- `assets/images/DSC01341.jpg`
- `assets/images/DSC01359.jpg`
- `assets/images/DSC01368.jpg`
- `assets/images/DSC01395.jpg`
- `assets/images/DSC01400.jpg`

### Independence Day Images
- `assets/images/independence_day/all_faculty_member.jpg`
- `assets/images/independence_day/all_staff_with_student.jpg`
- `assets/images/independence_day/flag.jpg`
- `assets/images/independence_day/flag_selute.jpg`
- `assets/images/independence_day/rukesh_speech.jpg`
- `assets/images/independence_day/student_performance.jpg`
- `assets/images/independence_day/student_speech.jpg`
- `assets/images/independence_day/teacher_speech.jpg`

---

## 13. JAVASCRIPT FUNCTIONALITY

### Global JavaScript (global.js)

**Features**:
1. **Navbar Auto-Hide on Scroll**
   - Hides navbar when scrolling down
   - Shows navbar when scrolling up
   - Adds compact style when scrolled past 50px

2. **Mobile Menu Toggle**
   - Hamburger menu for mobile devices
   - Toggle between ☰ and ✕ icons
   - Auto-close when clicking links

3. **Scroll Animations**
   - Animate elements when they enter viewport
   - Applies to: stats-item, section-title, animate-on-scroll classes
   - Triggers at 100px before element enters view

### Page-Specific JavaScript

#### Directors Page (director.js)
- Dynamically renders director cards from JavaScript object
- Loads director images, names, titles, and descriptions
- Creates structured HTML for each director

#### Research Page (research.js)
- Generates research area cards dynamically
- Modal functionality for detailed research information
- Staggered animation for cards (200ms delay between each)
- Click to view full details in modal overlay

#### Training Page (training.js)
- Staggered animations for training cards
- Hover effects with transform and scale
- Scroll-triggered animations for all sections
- 200ms delay between card animations

#### Gallery Page
- Image modal for enlarged view
- Click to open full-size image
- Modal overlay with image title and description

#### Contact Page (contact.js)
- EmailJS integration for form submission
- Form validation
- Success/error message handling

---

## 14. RESPONSIVE DESIGN BREAKPOINTS

### Mobile (max-width: 768px)
- Single column layouts
- Hamburger menu navigation
- Reduced font sizes
- Adjusted padding and spacing
- 95% container width

### Small Mobile (max-width: 480px)
- Single column stats grid
- Full-width CTA buttons
- Further reduced spacing

---

## 15. ANIMATION & INTERACTION PATTERNS

### Scroll Animations
- **Trigger Point**: 100px before viewport
- **Effect**: Fade in + translateY(0)
- **Transition**: 0.6s ease

### Card Hover Effects
- **Transform**: translateY(-10px)
- **Shadow**: Enhanced on hover
- **Transition**: 0.4s ease

### Button Hover Effects
- **Transform**: translateY(-3px)
- **Shadow**: Enhanced
- **Background**: Darker shade

### Navbar Behavior
- **Hide**: translateY(-100%) on scroll down
- **Show**: translateY(0) on scroll up
- **Compact**: Reduced padding when scrolled

---

## 16. EXTERNAL DEPENDENCIES

### Fonts
- Google Fonts: Lato (weights: 300, 400, 600, 700)
- URL: https://fonts.googleapis.com/css2?family=Lato:wght@300;400;600;700&display=swap

### JavaScript Libraries
- EmailJS Browser SDK (v3)
- URL: https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js

---

## 17. SEO & META INFORMATION

### Common Meta Tags (All Pages)
- Charset: UTF-8
- Viewport: width=device-width, initial-scale=1.0
- Favicon: assets/images/logo.png

### Page Titles
- Home: "Dhrishta Educational Foundation"
- About: "About Us - Dhrishta Educational Foundation"
- Directors: "Directors - Dhrishta Educational Foundation"
- Research: "Research - Dhrishta Educational Foundation"
- Training: "Training - Dhrishta Educational Foundation"
- Gallery: "Gallery - Dhrishta Educational Foundation"
- Contact: "Contact Us - Dhrishta Educational Foundation"

---

## 18. ORGANIZATIONAL INFORMATION

### Legal Status
Section-8 nonprofit organization under the Companies Act, 2013

### Registration
Tamil Nadu, India

### Mission
Advancing knowledge through cutting-edge research, innovative technologies, and evidence-based solutions in education, healthcare, and community development.

### Contact Details
**Address**: No.153, 3rd Link Road, Palkalai Nagar, Palavakkam, Chennai - 600041, Tamil Nadu, India
**Email**: dhrishtaeducation@gmail.com
**Phone**: +91 910 0044 339

---

## 19. TECHNICAL IMPLEMENTATION NOTES


### CSS Architecture
- Global styles in `assets/css/global.css`
- Page-specific styles in respective directories
- CSS variables for consistent theming
- Mobile-first responsive approach

### JavaScript Architecture
- Global functionality in `assets/js/global.js`
- Page-specific scripts in respective directories
- Event-driven architecture
- DOM manipulation for dynamic content

---

## 20. CONTENT GUIDELINES

### Tone & Voice
- Professional and authoritative
- Research-focused language
- Emphasis on evidence-based approaches
- Community-oriented messaging

### Key Messaging Themes
1. Scientific rigor and research excellence
2. Community impact and social welfare
3. Innovation and technology advancement
4. Education and skill development
5. Healthcare and public health

### Brand Values
- Research integrity
- Evidence-based solutions
- Community empowerment
- Innovation and excellence
- Collaborative partnerships

---

## END OF DOCUMENTATION

This comprehensive documentation contains all textual content, image references, styling details, functionality specifications, and structural information needed to recreate the Dhrishta Educational Foundation website with complete accuracy.
