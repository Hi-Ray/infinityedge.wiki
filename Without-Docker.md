## With samba
First rename the file [`.env.example`](https://github.com/Hi-Ray/infinityedge/blob/master/.env.example) to `.env` fill in the details for the samba share
otherwise an error will be thrown about missing environment variables.

Then run:
```shell
yarn
```

then:
```shell
yarn build
```

finally: 
```shell
yarn start
```


## Without Samba

Run
```shell
yarn
```
then:
```shell
yarn build
```
finally:
```shell
yarn start:scraper
```