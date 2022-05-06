毎回順番を忘れるのでメモ

順番は

```
-v Hostのディレクトリ:コンテナのディレクトリ
```

なので

```
docker run --gpus all -v ~/data:/root/data -it --name miacis_container miacis_image:latest bash
```

という感じで作ることが多いはず。