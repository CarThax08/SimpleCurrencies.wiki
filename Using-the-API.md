To use the API, download the plugin through Spigot or the GitHub release. Then, use your IDE to implement the JAR into your plugin.  
To add currency do: `SimpleCurrencies.addCurrency(CURRENCY_NAME, PLAYER_TO_EDIT, AMOUNT_TO_ADD);`  

To remove currency do: `SimpleCurrencies.removeCurrency(CURRENCY_NAME, PLAYER_TO_EDIT, AMOUNT_TO_REMOVE;)`  

To set the currency value do: `SimpleCurrencies.setCurrency(CURRENCY_NAME, PLAYER_TO_EDIT, AMOUNT_TO_SET);`  

To clear the currency do `SimpleCurrencies.clearCurrency(CURRENCY_NAME, PLAYER_TO_EDIT);`  

To get the currency value do `SimpleCurrencies.getCurrency(CURRENCY_NAME, PLAYER_TO_GET_FROM);`