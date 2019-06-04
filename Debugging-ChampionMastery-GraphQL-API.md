First, start app.

```
cd Homestead
vagrant up
```

Update `RIOTGAMES_API_KEY` in `.env` （https://developer.riotgames.com/）

Access to `/graphql-playground` and execute sample queries.

Sample Query 1

```
query {
  championMasteries(summonerName: "うたかた") {
    isChestGranted
  }
}
```

Sample Query 2 (More complex than Sample Query 1)

```

```

Want to know about schema, see `graphql/schema.graphql`