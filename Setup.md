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
```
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
#### 적용방법
```
ConfigModule.forRoot({
  isGlobal: true,
  envFilePath: '.env',
}),
```