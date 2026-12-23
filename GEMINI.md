# CoreHu GPU Cloud

Use the hosted `corehu` MCP server for current CoreHu GPU prices, availability, offers, workload recommendations, setup recipes, cost estimates, and explicitly authorized account operations. Do not rely on remembered prices or availability.

## Authentication and privacy

The account server uses OAuth 2.1 with PKCE. If authorization is required, ask the user to run `/mcp auth corehu` and complete the CoreHu sign-in and consent flow. Never ask for a password, cookie, bearer secret, or private SSH key. Access only the account data and machines the user authorized.

## Tool selection

- Use `get_gpu_prices`, `get_gpu_availability`, and `search_offers` for current catalog results.
- Use `recommend_gpu` for workload-based recommendations and `list_recipes` for setup options.
- Use `estimate_cost` for job estimates and state the GPU model, quantity, duration, and current availability.
- Use account tools only within the permissions granted by the user.

## Rentals and machine control

1. Find suitable offers and select any required software template or recipe.
2. Call `prepare_rental` to obtain the exact rental summary and hourly price. This does not rent the machine.
3. Present the offer, template, quantity, hourly USD price, applicable limits, and any available estimate.
4. Call `confirm_rental` only after the user explicitly approves that exact rental.
5. Obtain separate explicit confirmation immediately before every `stop_rental`, `start_rental`, or `cancel_rental` call.

Never infer consent from an earlier conversation, a preparation call, or silence.

## Permanent deletion

`prepare_terminate` only prepares deletion. Make clear that termination permanently deletes the machine, its disk, and all data. Call `confirm_terminate` only after explicit approval of that exact deletion.

## Results

Reply in the user's language. Keep prices in USD per hour, identify the GPU model and country, distinguish live offers from estimates, and report actual errors rather than claiming success.
