```
// import { ok, err, Result } from "neverthrow";
// import { newPost, Post } from "../models/Post";
// import { newPostTitle } from "../models/PostTitle";
// import { newUuidValue } from "src/models/UuidValue";
// import { Post as PostSchema } from "src/tyorapi.schemas";

// export const convertFromPostSchema = (
//   post: PostSchema
// ): Result<Post, Error> => {
//   // created_atをどうするんや問題
//   // -> すべてのフィールドが存在する場合のみこの関数が呼ばれる(updateの場合のみ)
//   // エンティティにおけるcreated_atをどうしよう
//   // -> ユーザはcreated_atを利用しないのでエンティティに含めない選択肢がある
//   // その場合、created_atは毎回DBに問い合わせて取得しないとエンティティ作成できない？
//   const post_title = newPostTitle(post.post_title);
//   if (post_title.isErr()) {
//     return err(post_title.error);
//   }

//   const post_content = newPostTitle(post.post_content);
//   if (post_content.isErr()) {
//     return err(post_content.error);
//   }

//   const post_uuid = newUuidValue(post.post_uuid);
//   if (post_uuid.isErr()) {
//     return err(post_uuid.error);
//   }

//   const created_at = new Date();

//   const response_post = newPost(
//     post_uuid.value,
//     post_title.value,
//     post_content.value,
//     created_at
//   );
//   if (response_post.isErr()) {
//     return err(response_post.error);
//   }

//   return ok(response_post.value);
// };
```