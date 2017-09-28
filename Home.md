## Communication

- Wangwang group: 287256076
- Slack: https://cnode.slack.com

## Work flow

- Write usage first
- Send PR for the usage, and got at least one `+1` or `LGTM`, then can merge.
- Write the impl codes or sub module on [ali-sdk](https://github.com/ali-sdk) like [ali-oss](https://github.com/ali-sdk/ali-oss) and [ali-rds](https://github.com/ali-sdk/ali-rds)
- Send PR for codes, and got at least one `+1` or `LGTM`, then can merge.
- Done.

## Secure env for tests

```bash
# ali-sdk env
# oss
export ALI_SDK_OSS_ID=your-oss-id
export ALI_SDK_OSS_ENDPOINT=your-oss-endpoint
export ALI_SDK_OSS_SECRET=your-oss-secret
export ALI_SDK_STS_BUCKET=your-sts-bucket
export ALI_SDK_STS_ROLE=your-sts-role
export ALI_SDK_STS_ID=your-sts-id
export ALI_SDK_STS_SECRET=your-sts-secret

# rds
export ALI_SDK_RDS_HOST=your-host
export ALI_SDK_RDS_USER=your-user
export ALI_SDK_RDS_PASSWORD=your-password
export ALI_SDK_RDS_DATABASE=your-database

#mqs
export ALI_SDK_MQS_ID=your-mqs-id
export ALI_SDK_MQS_SECRET=your-mqs-secret
export ALI_SDK_MQS_NAME=your-mqs-queue-name
```

Please contact @dead-horse or @fengmk2 to get the access of the secrets.

- [oss](https://sharelock.io/1/KMTF91U51CFQNaiqBF1_4GKmABaehylkRg-jpbooETk.s9wzpD/MYZI-uXPkvNsvHgOd1HoGucPQHCLzPJ75QKgUwfNaibVo0aXve/FQk35ddoepLG3MGKNIBGgTwwHgJkTdI397ewkwUTJp2d77CteT/T16LeYOGdPv14nYX091U7dWkQlpJtVUptWGlB0UJIOLyDkjwqN/rEPcoYLTNs07H37_zUcWg6QhllmyvLfA5AeJj3aym4_th7LqK1/Hw0WxAeurVhqIBoNA95M4tMsyanswuopFfqXMLZDtI22_xcTkK/UZvXzED0S7jz62fPgx0ubCVbCDM75V8pWvkk3fSaI3U09a8pQz/dVmDnXODYnbXiK4zYhCI8A6giXyKKReyVrQz3K8fDChF4XrvBa/lqZOVIa4wY9alU9rwrIjbWD6aRwRt1uo_ebzqT30mwiFtfaTuG/dnotBRUSW8ch_JZvNfwkpcuZP-JU75960_oPNq2rLbNPmHTZRw/AWQg9SEUEwo3vpoKzP0Fa3aRaW3hEp850KdyfObOkXI1KvTfJz/RqrL3fdIubPTrU1FStUHM8y9UCm-n5WmpA3iyboXe85mERATKQ/IZYAaCbP7tvOSupl2n8NFnFMjv0.yYtGzHq5YvOpqC5nJDDZ6Q/)
- [rds](https://sharelock.io/1/P5P1eYKxtD6e4ZBRBVW-SUEkiuxwQscK_ghuIv0m2BU.yjT1mT/URtA91kilsGJ5bvVEDQJlHtEypafHFHpSX2VUUMX1LGtokGK19/vIyBVoLEYaFSG6OsnewnQEqpSjuhmQfRK1jUnz1XUR6JPUBiqN/FWaBWnJAuFjDb_p__M-lLD7L65rlx6jVsB4iGzUC_VuZf6aoJM/w72Aj8N6XFoiihDoJYtne0TOxM9mJ_WYkLaf3R4QhooRAChOHL/PF-N_S1qHh8Ol6j3xyP6gXjCa64WE90vA-NPJojEQJrmuKaswj/epp_02mtR-97xOpJroWhlbJRpCqGosOJTGcb3ar_soTpL4jgUo/sQobOKBZaDc33kJC02z8YdvmDieHkWz7MbeHWMX4YANAk.lfVa/2wncUaSeoRBNRN0W0w)
- [mqs](https://sharelock.io/1/uIF7I71Gu7mRqHWCEqbempuvZ2mzbKz5HzUVzhiy3ss.auPG7j/7kRTbby5Qx62qx0LjNCe_D50duAKKOwwJx4YOZtbQoyFW8grW_/5pOCmlkSkFrFenFLekL3EjBJ5AxyhRBI7X04b--aK3ZhAX05nW/l_R1jYfLCLATC164AJNqi91mmx6vlHWmh6vxUCBOGoOJedTubw/eXt3TIqFYR6AYSe7HffE42EVL5ZkbQb5UdegZvfuRZx4BIko9n/8u-qCuR2o_lXs89VzwWZVQT5KmnjPLRiztXjQPXb7-ldfr-u7A/7ht7beUKCoddaW0.yCJ_EF9ByZgjj2rNk3qs1w)
- [ons](https://sharelock.io/1/AbXLnDfKcK5syo0rNnmIfYFagr-YZ9FdYjsV84rrQ0E.Q7hdg2/gPqxUCvlzQ2Kc6TEodWs3pOngxYpzKOAw-oCAgQZ4ZFZ8UF5HD/78NoP0krmaT7I4Ny_h7t4xhiAY2aLzwYlRwlHEmeEPeD7_6ZOI/J_QxBEFyEtAej_CMTL-5gJJS-dOA3lkyy8n3b7--0rJrSt2Vru/KY4Sdu6rwnsU9VZwAr-G2R_P8XiR4pHoHXuppYYbbcuu1PCQNK/rM8ajQMGMZg_PUqQWxaI6_zq0rr8gnmydeebKY0FBkkRRcDbat/v5eDQH6VrBSAqfMcoMEGWBMBeyFId3ClpO5LI0Bh1QFlvD9VbY/1LYQf3B475RvP5mpOgvdvx4xaCMdzSEXjbfZ6eQbDyT7QdF75S/hqr7u5Mclln66T718GxKCZ7XselJFPzxWyLv9Wos8gFIuNBl59/XhsrYXMf7In_W_qZQ84EvuB38CD5GubHsboVkuL0p3eOM4Vj3u/qGUQNUXa5CbGwHg1tKzP3E5eJLCiNX5DCTH2np-YDQJ5BOic27/Gy95jKwNTqowGT-n8vOpzn3b2ZIPDBZW2xaSI5NCYrbAMc9lbm/R-Vg751_pFx51fI1C4VoMBC44qgb5auUwtnEbl-DvKDuI2qb6b/-grhrQBp5wMZPBZMi5YfiOGQJxSMhxfGLjTwOJhCnojlcjls1Z/DMEaYzol0xDRdJYG5VwlaKUyIU_iAMfhFU7XZI_T3cqXdI3Pxg/XaCm0n2iJIJMjh0FE.G5xap1BPeUo3wZzXanJa8A)
