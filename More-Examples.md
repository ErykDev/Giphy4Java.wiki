### Requesting '/v1/gifs/random' for random gif
```
        SingleResultRequest srr = gs.getRandomEndpointRequestBuilder()
                .setTag("food")
                .setOnSuccess(new OnSingleSearchSuccess() {
                    @Override
                    public void run(Result result) {
                        System.out.println(result.getImages().getFixedHeight().getUrl());
                    }
                }).build();

        try {
            srr.execute(); //.execute() also returns Result
        } catch (NoResultException e) {
            e.printStackTrace();
        }
```

## Requesting '/v1/stickers/random' for random sticker
```
        SingleResultRequest srr = gs.getRandomStickerBuilder()
                .setTag("food")
                .setOnSuccess(new OnSingleSearchSuccess() {
                    @Override
                    public void run(Result result) {
                        System.out.println(result.getImages().getFixedHeight().getUrl());
                    }
                }).build();

        try {
            srr.execute();
        } catch (NoResultException e) {
            e.printStackTrace();
        }
```

## Requesting '/v1/gifs/search' for gifs
```
        MultiResultRequest mrr = gs.getSearchRequestBuilder()
                .setLanguage(Language.English) //search query language
                .setOffset(5)
                .setLimit(5)
                .setQuery("guy fieri") // searching query
                .setOnSuccess(new OnMultiSearchSuccess() {
                    @Override
                    public void run(List<Result> list) {
                       list.forEach(gif -> {
                           System.out.println(gif.getImages().getFixedHeight().getUrl());
                       });
                    }
                }).build();

        try {
            mrr.execute();
        } catch (NoResultException e) {
            e.printStackTrace();
        }
```

## Requesting '/v1/stickers/search' for stickers
```
        MultiResultRequest srr = gs.getStickersSearchBuilder()
                .setLanguage(Language.English)
                .setOffset(5)
                .setLimit(5)
                .setQuery("coffee") //searching query
                .setOnSuccess(new OnMultiSearchSuccess() {
                    @Override
                    public void run(List<Result> list) {
                       list.forEach(gif -> {
                           System.out.println(gif.getImages().getFixedHeight().getUrl());
                       });
                    }
                }).build();

        try {
            srr.execute();
        } catch (NoResultException e) {
            e.printStackTrace();
        }
```

## Requesting '/v1/gifs/{ID}' getting gif by ID
```
        SingleResultRequest srr = gs.getIDRequestBuilder()
                .setID("feqkVgjJpYtjy")
                .setOnSuccess(new OnSingleSearchSuccess() {
                    @Override
                    public void run(Result result) {
                        System.out.println(result.getImages().getFixedHeight().getUrl());
                    }
                }).build();

        try {
            srr.execute();
        } catch (NoResultException e) {
            e.printStackTrace();
        }
```

## Requesting '/v1/gifs/translate' looking for gif (you don't have to specify language)
```
        SingleResultRequest srr = gs.getTranslateSearchBuilder()
                .setQuery("pizza") //searching query
                .setWeirdness(1) //specifying weirdness of gif
                .setOnSuccess(new OnSingleSearchSuccess() {
                    @Override
                    public void run(Result res) {
                        System.out.println(res.getImages().getFixedHeight().getUrl());
                    }
                })
                .build();

        try {
            System.out.println(srr.execute()
                    .getData()
                    .getImages()
                    .getFixedHeight()
                    .getUrl());
        } catch (NoResultException e) {
            e.printStackTrace();
        }
```

## Requesting '/v1/stickers/translate' looking for single sticker(you don't have to specify language)
```
        SingleResultRequest srr = gs.getStickersTranslateSearchBuilder()
                .setQuery("pizza") //searching query
                .setOnSuccess(new OnSingleSearchSuccess() {
                    @Override
                    public void run(Result res) {
                        //one Way
                        System.out.println(res.getImages().getFixedHeight().getUrl());
                    }
                })
                .build();

        try {
            //second Way
            System.out.println(srr.execute()
                    .getData()
                    .getImages()
                    .getFixedHeight()
                    .getUrl());
        } catch (NoResultException e) {
            e.printStackTrace();
        }
    }
```

## Requesting '/v1/gifs/trending' looking for trending gifs
```
        MultiResultRequest srr = gs.getTrendingRequestBuilder()
                .setLimit(5)
                .setOffset(5)
                .setOnSearchSuccess(new OnMultiSearchSuccess() {
                    @Override
                    public void run(List<Result> Data) {
                        Data.forEach(gif -> {
                            System.out.println(gif.getImages().getFixedHeight().getUrl());
                        });
                    }
                }).build();

        try {
             srr.execute();
        } catch (NoResultException e) {
            e.printStackTrace();
        }
```

## Requesting '/v1/stickers/trending' looking for trending stickers
```
        MultiResultRequest srr = gs.getTrendingStickersBuilder()
                .setLimit(5)
                .setOnSearchSuccess(new OnMultiSearchSuccess() {
                    @Override
                    public void run(List<Result> Data) {
                        Data.forEach(gif -> {
                            System.out.println(gif.getImages().getFixedHeight().getUrl());
                        });
                    }
                }).build();

        try {
             srr.execute();
        } catch (NoResultException e) {
            e.printStackTrace();
        }
```