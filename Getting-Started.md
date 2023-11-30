## Prerequisites

Before you begin, ensure you have the following prerequisites installed on your machine:

-   [Node.js](https://nodejs.org/) (Minimum version 18)
-   [npm](https://www.npmjs.com/)
-   [pnpm](https://pnpm.io/)

## Getting Started

1. **Clone the repository:**

    ```bash
    git clone https://github.com/0xsrmist/Main-Website.git
    ```

2. **Install dependencies:**

    ```bash
    cd Main-Website
    pnpm install # Install `pnpm` using `npm i -g pnpm`
    ```

3. **Create a .env.local file:**

    Create a `.env.local` file using `.env.sample` as a reference. Fill in the required environment variables:

    ```env
    NEXT_PUBLIC_SANITY_PROJECT_ID=""
    NEXT_PUBLIC_SANITY_DATASET=""
    GMAIL_EMAIL=""
    GMAIL_PASSWORD=""
    ```

For access to NEXT_PUBLIC_SANITY_PROJECT_ID and NEXT_PUBLIC_SANITY_DATASET, contact the code maintainers or refer to the [Sanity documentation](https://www.sanity.io/docs).

To obtain GMAIL_EMAIL and GMAIL_PASSWORD, follow [Google's instructions](https://support.google.com/mail/answer/185833?hl=en) on how to set up an app password.

## Accessing the Repository

Clone the repository from [GitHub URL](https://github.com/0xsrmist/Main-Website) and set up your local working directory.