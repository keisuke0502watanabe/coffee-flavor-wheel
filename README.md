# Coffee Flavor Wheel

This is a web application that provides an interactive coffee flavor wheel. Users can explore different coffee flavors, select them, and submit their findings as a survey. The application is built with Next.js and uses D3.js for the data visualization.

## Features

*   **Interactive Flavor Wheel:** A sunburst chart built with D3.js to visualize the hierarchy of coffee flavors.
*   **Flavor Selection:** Users can click on categories, subcategories, or individual flavors to select them.
*   **Survey Submission:** A form allows users to submit their name, age, the coffee's name, and their selected flavors.
*   **Results Display:** The application displays the 10 most recent survey submissions in a table.
*   **CSV Export:** Users can download all submitted survey data as a CSV file.
*   **Responsive Design:** The layout adapts to different screen sizes.

## Tech Stack

*   **Framework:** [Next.js](https://nextjs.org/)
*   **Language:** [TypeScript](https://www.typescriptlang.org/)
*   **UI Library:** [React](https://reactjs.org/)
*   **Data Visualization:** [D3.js](https://d3js.org/)
*   **Styling:** [Tailwind CSS](https://tailwindcss.com/)
*   **Database:** [Vercel KV](https://vercel.com/storage/kv)
*   **Deployment:** [Vercel](https://vercel.com/)

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

*   Node.js (v18 or later)
*   npm, yarn, pnpm, or bun

### Installation

1.  Clone the repo. You will need to replace `your_username` with the actual username or organization name.
    ```sh
    git clone https://github.com/your_username/coffee-flavor-wheel.git
    ```
2.  Install NPM packages
    ```sh
    npm install
    # or
    yarn install
    # or
    pnpm install
    # or
    bun install
    ```
3.  Run the development server
    ```sh
    npm run dev
    # or
    yarn dev
    # or
    pnpm dev
    # or
    bun dev
    ```
4.  Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Data

The coffee flavor data is sourced from the `public/coffeeflavorwheel.csv` file. Survey submissions are stored in a Vercel KV database. For local development, you will need to set up your own Vercel KV store and add the necessary environment variables.

## Deployment

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme).
