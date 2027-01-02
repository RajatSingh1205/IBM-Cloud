# E-Commerce Chatbot with IBM watsonx Orchestrate

**E-Commerce Bot** is a shopping assistant built in the AI assistant builder of IBM watsonx Orchestrate (Sydney, `au-syd`). It shows product categories, lists products, asks for a payment method and ends the conversation.

## Prerequisites

- An IBM Cloud account
- A watsonx Orchestrate instance (a trial was used here)

## 1. Open watsonx Orchestrate

Launch the instance from IBM Cloud. Assistants are listed under **Active inventory > Assistants**.

![watsonx Orchestrate home page](Screenshot%202027-01-02%20192313.png)

## 2. Create the assistant and action

Create an assistant named `E-Commerce Bot`, open **Actions** and select **New action**. The action created here is **What Products do you have**, with 11 steps.

![Actions page](Screenshot%202027-01-02%20192404.png)

## 3. Add the trigger phrase and steps

The action starts when the customer says `What Products do you have`. Each following step is added with **New step**, with its message, customer options and condition.

![Action editor](Screenshot%202027-01-02%20192655.png)

## 4. Conversation flow

![Flow of the action](What%20Products%20do%20you%20have.png)

| Step | Runs when | What happens |
|---|---|---|
| 1 | Action starts | Customer picks a category: Electronics, Decor, Pharmacy, Snacks or Grocery |
| 2 to 6 | Matching category is picked | Assistant shows that category's products |
| 7 | After a product step | Customer picks COD, UPI or Credit Card |
| 8 | COD | Order is confirmed |
| 9, then 11 | UPI | Customer picks a UPI provider, then gets a thank-you message |
| 10 | Credit Card | Customer picks a card type, such as Visa or RuPay |

## 5. Test the assistant

Select **Preview**, type `What Products do you have` and follow each category and payment path.

## Known issues and improvements

- Steps 3, 5 and 6 say "Pharmacy products" but show Decor, Snacks and Grocery. Each message should name its own category.
- Step 10 asks "What UPI provider you use?" for a card payment. It should ask "Which card do you use?"
- The Credit Card path ends without a confirmation or thank-you message.
- Only one example phrase is set. Adding phrases such as "Show me your products" would help the assistant recognise the request.
