Snowflake provides a basic framework for Polymer based themes

    <snowflake-model-data gamesModel="{{gamesModel}}" platformsModel="{{platformsModel}}" platformsQuery="{{platformsQuery}}" gamesQuery="{{gamesQuery}}"></snowflake-model-data>
    <snowflake-model-display selectedGame="{{selectedGame}}" selectedPlatform="{{selectedPlatform}}" displayModel="{{displayModel}}" displayMode="{{displayMode}}"></snowflake-model-display>
    <snowflake-controller-view platformViews="{{platformViews}}" gameViews="{{gameViews}}" currentViews="{{currentViews}}" displayMode="{{displayMode}}" selectedView="{{selectedView}}"></snowflake-controller-view>
			

|Variable|Purpose|
|--------|-------|
|gamesModel|Interface for `snowflake.api.games` brought into Polymer scope|
|platformsModel|Interface for `snowflake.api.platforms` brought into Polymer scope|
|gamesQuery|Current search query for displayed games. If query is none it is set to all games for current system|
|platformsQuery|Current search query for displayed platforms. If query is none it is set to all platforms|
|selectedGame|Currently selected `snowflake.api.games` object|
|selectedPlatform|Currently selected `snowflake.api.platforms` object|
|displayModel|Standardized model for mainbar to display, such as title, description, and data table|
|displayMode|Display either Games or Platforms|
|platformViews|Array of views that are to display Platform information|
|gameViews|Array of views that are to display Game information|
|currentViews|Current available array of views depending on `displayMode`|
|selectedView|The current active view|

## Design Pattern
