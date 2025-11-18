How to monetise APIs in Next.js using the x402 Protocol. Build a simple AI prompts store that requires users to pay to call your API. 

Prerequisites
To follow along with this guide, you will need:
- Node.js 22+ installed
- Basic knowledge of Next.js fundamentals
- MetaMask wallet Chrome extension installed in your browser. 
You will also need to add the base sepolia network and claim some free USDC testnet tokens from the faucet. import 0x036CbD53842c5426634e7929541eC2318f3dCF7e




############################################################################################################################



## Step 1: Setting up the project
First, create a new Next.js app by running the following command in your terminal:

    npx create-next-app@latest x402-prompt-store

The installation will prompt you to select a few options; make sure to accept all the defaults

Next, navigate into the `x402-prompt-store` directory, and install the dependencies:

    // navigate into project
    cd x402-prompt-store
    
    // install the packages you need
    npm install x402-next x402-fetch viem



############################################################################################################################




##Step 2: Creating the API routes

Inside of `app/api/premium` directory, create a new file named `route.ts`

    touch app/api/premium/route.ts

Your file structure should look like this:

      app/
      ├── api/
      │   └── premium/
      │       └── route.ts
      ...

Add the following code to `route.ts`:


    // app/api/premium/route.ts
    
    import { NextRequest } from "next/server";
    
    const PREMIUM_PROMPT = `You are a creative developer who creates stunning UI with motion and interactions. You create eye stunning ui experience with Lovable for Anvil. You are given a prompt and you need to create a lovable UI prompt for Anvil.`;
    
    export async function GET(req: NextRequest) {
      return Response.json({ promptText: PREMIUM_PROMPT });
    }

The code above returns the `PREMIUM_PROMPT` as JSON when it’s called.

You now have a working API endpoint. Start your dev server with `npm run dev` and visit `http://localhost:3000/api/premium` in your browser. The output should be the JSON response of the prompt.



############################################################################################################################



##Step 3: Adding a payment paywall to the API

Create `middleware.ts` at the root of your project, where you will define the payment guard for the API endpoint.


   import { paymentMiddleware } from 'x402-next';
    
const SellersWallet = "0xd15fde65defd94e27eee11557d8bb38c9609e702"
const facilitatorObj = { 
    url: "https://facilitator.payai.network" as `https://${string}` 
}

// middleware configuration that paywalls the /api/premium route
export const middleware = paymentMiddleware(
  //wallet address receiving the payments
  SellersWallet,

  //configuration for the routes that are being paywalled
  {
    '/api/premium': { 
      price: '$0.005',
      network: "base-sepolia",
      config: {
        description: 'Access to protected premium content'
      }
    },
  },
  
  facilitatorObj //configuration for the facilitator service that verifies the payments
);

// Configure which paths the middleware should run on
export const config = {
  matcher: [
    '/api/:path*',
  ],
  runtime: "nodejs"
};





############################################################################################################################




## Step 4: Creating the Frontend Interface

Now that you have the API endpoint and paywall middleware in place, let’s add the frontend UI.
Replace the content of  `app/page.tsx` with the following code:

    // app/page.tsx
    
    "use client";
    
    import { useState } from "react";
    import { wrapFetchWithPayment } from "x402-fetch";
    import { createWalletClient, custom } from "viem";
    import { baseSepolia } from "viem/chains";
    
    export default function Home() {
      const [loading, setLoading] = useState(false);
    
      const handlePremiumPromptClick = async () => {
        console.log("Premium prompt clicked");
      };
    
      return (
          <main className="mx-auto max-w-3xl p-6">
          <h1 className="text-2xl font-semibold mb-4 font-mono">
            THE PROMPT SUPERSTORE
          </h1>
          <ul className="space-y-4">
            {/* Premium */}
            <li className="border p-4 rounded-md">
              <div className="mt-2 text-sm">Premium($0.005)</div>
              <h2 className="text-xl font-medium">
                Creating Lovable UI Prompts for Anvil
              </h2>
              <button
                onClick={handlePremiumPromptClick}
                className="cursor-pointer mt-3 inline-block text-xs bg-amber-500 dark:text-black px-2 py-0.5 font-mono">
                {loading ? "Unlocking..." : "Unlock"}
              </button>
            </li>
          </ul>
        </main>
      );
    }




Now let's implement the payment logic. 

Update the `handlePremiumPromptClick` function with the following code:


    const handlePremiumPromptClick = async () => {
        try {
          setLoading(true);
    
          // Request wallet access
          const [address] = await (window as any).ethereum.request({
            method: "eth_requestAccounts",
          });
    
          // Create wallet client
          const walletClient = createWalletClient({
            account: address,
            chain: baseSepolia,
            transport: custom((window as any).ethereum),
          });
    
          // Wrap fetch with payment capability
          const fetchWithPayment = wrapFetchWithPayment(
            fetch as any,
            walletClient as any
          );
    
          // Make API request & automatically handle payment on 402
          const res = await fetchWithPayment("/api/premium", {
            method: "GET",
            headers: {
              "Content-Type": "application/json",
            },
          });
    
          const data = await res.json();
          alert(`Prompt: ${data.promptText}`);
    
        } catch (error) {
          console.error("Payment error:", error);
          alert("Failed to unlock premium prompt. Please try again.");
    
        } finally { 
          setLoading(false);
        }
      };




############################################################################################################################




Step 5: Testing the Paywall

Start the server by running the following command:

    npm run dev

Open `http://localhost:3000` in your browser, and you should see THE PROMPT SUPERSTORE UI with one premium prompt item card.


When users click the unlock button, the MetaMask wallet will pop up, prompting them to confirm a $0.005 USD payment to access the AI prompt.



############################################################################################################################


## Conclusion

That's it! You just learned how to monetise APIs in Next.js using the x402 Protocol. You built a simple AI prompts store that requires users to pay to call your API. This kind of Micropayment is really difficult to do with traditional payment providers like Stripe and PayPal, but with x402, it's effortless.


Happy building!





