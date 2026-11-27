<div align="center">

<img src="./doc/logo.png" alt="GMTDevs Academy" width="220" />

# GMTDevs Academy

GMTDevs Academy is a technology education platform offering live,
instructor-led online training in frontend development, backend
development and UI/UX design.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)


</div>

---

![GMTDevs website preview](./doc/website-preview.png)
# GMTDevs Academy

GMTDevs Academy is a technology education platform offering live,
instructor-led online training in frontend development, backend
development and UI/UX design. The website introduces the Academy,
explains its learning approach and pathways, and provides information
for prospective students and organisations interested in training
partnerships.

**Live application:** [academy.gmtdevs.com](https://academy.gmtdevs.com)

## Key Features

-   Information about the Academy's live, instructor-led online learning
    model and small-cohort approach.
-   Course information for frontend development, backend development and
    UI/UX design.
-   Beginner, intermediate and advanced learning pathways for each
    discipline.
-   Partnership information for schools, NGOs and other organisations.
-   Contact and enquiry form with email delivery and an automatic
    acknowledgement response.
-   Responsive layouts, reusable interface components and page-level SEO
    metadata.

## Tech Stack

-   **Frontend:** Next.js, React, JavaScript, CSS Modules.
-   **Animations:** Motion for React.
-   **Email integration:** Nodemailer.
-   **Deployment:** Vercel.

## Getting Started

### Prerequisites

-   Node.js
-   npm

### Installation

Clone the repository and move into the project directory:

``` bash
git clone <repository-url>
cd <project-directory>
```

Install the project dependencies:

``` bash
npm install
```

### Environment Configuration

Create a `.env.local` file in the project root and configure the
environment variables required by the application.

The website uses environment variables for its site configuration and
Nodemailer email integration. Use the exact variable names referenced in
the project's email configuration. Do not commit `.env.local` or any
file containing credentials to version control.

For deployment, configure the same required variables in the Vercel
project settings.

### Run Locally

Start the development server:

``` bash
npm run dev
```

Open <http://localhost:3000> in your browser.

### Production Build

Create an optimised production build:

``` bash
npm run build
```

Run the production build locally:

``` bash
npm run start
```

These commands use the standard Next.js project scripts.

## Project Preview

Visit the [live GMTDevs Academy website](https://academy.gmtdevs.com) to
explore the application.


------------------------------------------------------------------------

**Developed and maintained by GMTDevs Global.**
