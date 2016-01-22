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

Please contact @dead-horse to get the access of the secrets.

- [oss](https://sharelock.io/1/KMTF91U51CFQNaiqBF1_4GKmABaehylkRg-jpbooETk.s9wzpD/MYZI-uXPkvNsvHgOd1HoGucPQHCLzPJ75QKgUwfNaibVo0aXve/FQk35ddoepLG3MGKNIBGgTwwHgJkTdI397ewkwUTJp2d77CteT/T16LeYOGdPv14nYX091U7dWkQlpJtVUptWGlB0UJIOLyDkjwqN/rEPcoYLTNs07H37_zUcWg6QhllmyvLfA5AeJj3aym4_th7LqK1/Hw0WxAeurVhqIBoNA95M4tMsyanswuopFfqXMLZDtI22_xcTkK/UZvXzED0S7jz62fPgx0ubCVbCDM75V8pWvkk3fSaI3U09a8pQz/dVmDnXODYnbXiK4zYhCI8A6giXyKKReyVrQz3K8fDChF4XrvBa/lqZOVIa4wY9alU9rwrIjbWD6aRwRt1uo_ebzqT30mwiFtfaTuG/dnotBRUSW8ch_JZvNfwkpcuZP-JU75960_oPNq2rLbNPmHTZRw/AWQg9SEUEwo3vpoKzP0Fa3aRaW3hEp850KdyfObOkXI1KvTfJz/RqrL3fdIubPTrU1FStUHM8y9UCm-n5WmpA3iyboXe85mERATKQ/IZYAaCbP7tvOSupl2n8NFnFMjv0.yYtGzHq5YvOpqC5nJDDZ6Q/)
- [rds](https://sharelock.io/1/g78ehTISF-eRm3yKcyBQaD1I4BNOxkVqU9bITrmeaq4.O_Rk4H/eWQNxJmBGBRfXhkYRSheUkEClcjWJBfMVZyF3QZUN7G63u63Gt/5lPIl73uJ9jO7Ba91TcVRwlVChZ_vxzaSeoCEXZFnhes48muTu/t7Xfm5hRdG2XoB6_6aoETvVAhTvpT-IN3dh9WqNQfrsIp9S6as/x0TsN6XFS0F1NWhoHzL469HWUGqyfLD95R_OH4h_lIngOo3HS1/9p5Qs4HwVLkveQRJcdyE67YxGutokqLYkZviVCvEw5RuIgPq1W/Ljv2hwmsZLJjjLPgiww8fhYiptLvk3vus4fjW4vk5KioJmr14t/aYU7wZgJZVu3BhX9gddjOrKj3yaiwTL_xyYGI.RL52AuS9qrY3/WJCl7Ek-Jg)
- [mqs](https://sharelock.io/1/uIF7I71Gu7mRqHWCEqbempuvZ2mzbKz5HzUVzhiy3ss.auPG7j/7kRTbby5Qx62qx0LjNCe_D50duAKKOwwJx4YOZtbQoyFW8grW_/5pOCmlkSkFrFenFLekL3EjBJ5AxyhRBI7X04b--aK3ZhAX05nW/l_R1jYfLCLATC164AJNqi91mmx6vlHWmh6vxUCBOGoOJedTubw/eXt3TIqFYR6AYSe7HffE42EVL5ZkbQb5UdegZvfuRZx4BIko9n/8u-qCuR2o_lXs89VzwWZVQT5KmnjPLRiztXjQPXb7-ldfr-u7A/7ht7beUKCoddaW0.yCJ_EF9ByZgjj2rNk3qs1w)
