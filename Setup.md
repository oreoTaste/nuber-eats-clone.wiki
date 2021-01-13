## 0. nest.cli 설치
```
$ npm i -g @nestjs/cli
```

## 1. graphql 설치
```
$ npm i @nestjs/graphql graphql-tools graphql apollo-server-express
```

## 2. class-validator, class-transformer 설치 및 적용
* 타입의 유효성 검사 : class-validator
* 타입 자동 변환 기능 : class-transformer

#### 설치방법
```
$ npm i --save class-validator class-transformer
```
#### 적용방법 1 (entity에 적용)
``` typescript
import { IsString, IsNumber } from 'class-validator';
@IsString()
readonly title: string;

@IsNumber()
readonly year: number;

@IsString({ each: true })
readonly genres: string[];
```
#### 적용방법 2 (app에 전역파이프 적용)
``` typescript
import { ValidationPipe } from '@nestjs/common';

app.useGlobalPipes(new ValidationPipe({
    whitelist: true,            // validation을 위한 decorator가 붙어있지 않은 속성들은 제거
    forbidNonWhitelisted: true, // whitelist 설정을 켜서 걸러질 속성이 있다면 아예 요청 자체를 막도록 (400 에러)
    transform: true,            // 요청에서 넘어온 자료들의 형변환
}));
```

## 3. mapped-types 설치 및 적용
#### 설치방법
```
$ npm i @nestjs/mapped-types
```
#### 적용방법 1 (PartialType 사용례 : 신규 entity 작성시에 적용)
``` typescript
import { PartialType } from '@nestjs/mapped-types';
import { conventionalDTO } from './create.dto';

export class newDTO extends PartialType(conventionalDTO) {}
```
## 4. progreSQL 설치 및 적용
#### 설치방법
```
$ npm i --save @nestjs/typeorm typeorm pg
```
#### 적용방법
``` typescript
TypeOrmModule.forRoot({
  type: 'postgres',
  host: 'localhost',
  port: 5432,
  username: 'oreoTaste',
  password: '1234',
  database: 'nuber-eats',
  synchronize: true,
  logging: true,
}),
```

## 5. dotenv 환경설정 별도파일로 분리하기(외부파일)
#### 설치방법
```
$ npm i --save @nestjs/config cross-env
```
#### 적용방법1 (package.json에서)
```
"start": "cross-env NODE_ENV=prod nest start",
"start:dev": "cross-env NODE_ENV=dev nest start --watch",
```
#### 적용방법2 (app.module.ts에서)
``` typescript
ConfigModule.forRoot({
  isGlobal: true,
  envFilePath: process.env.NODE_ENV === 'dev' ? '.env.dev' : '.dev.test',
  ignoreEnvFile: process.env.NODE_ENV === 'prod',
}),
```

#### 적용방법3 (.env.dev에서)
```
DB_HOST = 'localhost'
DB_PORT = 5432
DB_USERNAME = 'oreoTaste'
DB_PASSWORD = '1234'
DB_NAME = 'nuber-eats'
```

#### 적용방법4 (app.module.ts에서)
``` typescript
TypeOrmModule.forRoot({
  type: 'postgres',
  host: process.env.DB_HOST,
  port: +process.env.DB_PORT,
  username: process.env.DB_USERNAME,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  synchronize: true,
  logging: true,
}),
```

## 6. 환경설정 변수 유효성 검사하기 (joi)
#### 설치방법
```
$ npm i joi
```
#### 적용방법1
``` typescript
validationSchema: Joi.object({
  NODE_ENV: Joi.string().valid('prod', 'dev').required(),
  DB_HOST: Joi.string().required(),
  DB_PORT: Joi.string().required(),
  DB_USERNAME: Joi.string().required(),
  DB_PASSWORD: Joi.string().required(),
  DB_NAME: Joi.string().required(),
}),
```
## 7. 암호화 모듈 (bcrypt)
#### 설치방법
```
$ npm i bcrypt @types/bcrypt --dev-only
```
#### 적용방법
``` typescript
@BeforeInsert()
async hasPassword(): Promise<void> {
  this.password = await bcrypt.hash(this.password, 10);
}
```
## 8. 웹토큰 모듈(jsonwebtoken)
#### 설치방법
```
$ npm install jsonwebtoken
$ npm i @types/jsonwebtoken --only-dev (typescript용)
```
## 9. UUID 모듈
#### 설치방법
```
$ npm i uuid
```

#### 적용방법
``` typescript
import { v4 as uuidv4 } from 'uuid';
uuidv4();
```
## 10. got 모듈
#### 설치방법
```
$ npm i got
```
#### 적용방법 (fetch혹은 ajax와 유사함)
``` typescript
import got from 'got';
await got(`https://api.mailgun.net/v3/${this.options.domain}/messages`, {
  headers: {
    Authorization: `BASIC ${Buffer.from(
      `api:${this.options.apiKey}`,
    ).toString('base64')}`,
  },
  method: 'POST',
  body: form,
});
```
## 11. form-data 모듈
#### 설치방법
```
$ npm i form-data
```

#### 적용방법
``` typescript
import * as FormData from 'form-data';
const form = new FormData();
form.append('from', `YK <mailgun@${this.options.domain}>`);
to.forEach((el) => form.append('to', el));
form.append('subject', subject);
form.append('template', content);
variables.forEach((el) => form.append(el.key, el.value));
```