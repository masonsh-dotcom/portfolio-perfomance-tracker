Portfolio Performance Tracker

A CISC106 final project built with Python and Drafter. Users can record stock holdings, manually update prices, and track portfolio values, investment returns, cash balances, and progress toward an investment goal.

Developer

Name: Mason Shimp

UD Email: masonsh@udel.edu

Deployed Website

Open Portfolio Performance Tracker

Video Demonstration

Watch the project demonstration here:https://youtu.be/ALBLvcB5iMw

Features

Add stock holdings, including fractional shares.

Update current stock prices manually.

View cost basis, current value, and dollar and percentage gains or losses.

Cancel a price edit without saving changes.

Confirm or cancel before removing a holding.

Customize the portfolio name, investment goal, and cash balance.

View goal progress, including cash.

Automatically save and restore the portfolio in the same browser.

How to Use

Open the deployed website.

Choose Add Stock and enter a ticker symbol, number of shares, purchase price per share, and current price per share.

Select Save stock to view the holding.

Use Holdings to edit prices or remove holdings.

Use Settings to change the portfolio name, set a goal, or add cash.

Open Summary to review performance and goal progress.

Prices are entered manually and do not update automatically from the stock market.

Saving and Limitations

The portfolio is saved in the browser’s local storage and restored after refreshing or reopening the website in the same browser.

Saved portfolios do not sync across browsers or devices.

Clearing the website’s browser data removes the saved portfolio.

Private browsing may discard saved data when the session ends.

If browser saving is unavailable, the website displays a warning.

Stock returns compare the recorded current value with the purchase cost basis. Cash contributes to portfolio value and goal progress but is excluded from stock returns.

Course Concepts

The project includes:

Stock and State dataclasses.

Four modified State fields: stocks, portfolio_name, investment_goal, and cash_balance.

A list[Stock] for portfolio holdings.

Multiple pages and 12 routes.

User inputs, loops, and conditional statements.

Type annotations, function docstrings, and automated tests.

Testing

The project includes 15 automated tests covering routes, calculations, validation, State updates, removal confirmation, and browser-storage handling.

To run the tests after installing the project requirements:

python -m unittest -v

Project Files

main.py — application code.

test_tracker.py — automated tests.

requirements.txt — required Drafter version.

.github/workflows/pages.yml — testing, compilation, and GitHub Pages deployment.

AI-CONVERSATION.md — AI assistance documentation.

Acknowledgments

Built with Drafter. ChatGPT assisted with development, debugging, testing, and documentation.
