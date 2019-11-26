# web api spec

# main api - enter event by event code

-   http/REST like api
-   method GET
-   query = {
    eventCode: String!
    }

# main api - enter event by URL

-   http/REST like api
-   method GET
-   query = {
    invitationCode: String!
    }

# host user login

    -   ????
    -   네이버 오어스를 버린다

# guest api - question tab - 질문 추가

-   websocket
-   req json scheme

    ```javascript
    const req = {
        target:"question",
        reqType: "create",
        data: {
            userId:ID!,
            userName: String! ,
            isAnonymous: boolean!,
            question: String!,
        }
    };
    ```

-   res json scheme

    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason:!String,
        questionId: ID!
    };
    ```

# guest api - question tab - 질문 수정

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"question",
        reqType: "update",
        data: {
            questionId:ID!,
            question: String!,
        }
    };

    ```

-   res json scheme

    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# guest api - question tab - 질문 삭제

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"question",
        reqType: "delete",
        data: {
            questionId:ID!,
        }
    };
    ```

-   res json scheme

    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# guest api - question tab - 질문 실시간 listen

-   프로토콜 websocket

-   just listen socket

    ```javascript
    const res = {
        target:"question",
        resType:oneof(["update", "delete", "create"])
        data:{
            id: ID!,
            eventId: ID!,
            userName: String!,
            guestId: ID,
            hostId: ID?,
            date: Date!,
            question: String,
            isAnonymous: Boolean,
            status: String,
            isStared: Boolean,
            isShowEditButton: Boolean!,
            isLike: Boolean!,
            likeCount: Number!,
            emoji:[],
            reply:[]
        }
    }
    ```

# guest api - question tab - 질문 좋아요

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionLike",
        reqType: "update",
        data: {
            questionId:ID!,
            userId:ID!
            likesId:ID!
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
        likesId:ID!
    };
    ```

# guest api - question tab - 질문 좋아요 취소

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionLike",
        reqType: "delete",
        data: {
            LikesId:ID!
            userId:ID!
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# guest api - question tab - 질문 이모지 추가

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionEmoji",
        reqType: "update",
        data: {
            questionId:ID!,
            userId:ID!
            emojiName:String!
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
        emojiId:ID!
    };
    ```

# guest api - question tab - 질문 이모지 제거

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionEmoji",
        reqType: "delete",
        data: {
            emojiId:ID!
        }
    };
    ```

-   res json scheme

    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# guest api - question tab - 질문 댓글 추가

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionReply",
        reqType: "create",
        data: {
            questionId:ID!,
            userId:ID!,
            contents:String!
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
        replyID:ID!
    };
    ```

# guest api - question tab - 질문 댓글 수정

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionReply",
        reqType: "update",
        data: {
            questionId:ID!,
            userId:ID!
            replyId:ID!,
            contents:String!
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# guest api - question tab - 질문 댓글 삭제

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionReply",
        reqType: "delete",
        data: {
            questionId:ID!,
            userId:ID!,
            replyId:ID!
        }
    };
    ```

-   res json scheme

    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# guest api - question tab - 질문 댓글 이모지 추가

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionReplyEmoji",
        reqType: "create",
        data: {
            userId:ID!,
            replyId:ID!,
            emojiName:String!
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
        emojiId:ID!
    };
    ```

# guest api - question tab - 질문 댓글 이모지 제거

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionReplyEmoji",
        reqType: "delete",
        data: {
            userId:ID!,
            replyId:ID!,
            emojiId:ID!,
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# guest api - question tab - 질문 댓글 좋아요

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionReplyLike",
        reqType: "create",
        data: {
            questionId:ID!,
            userId:ID!
            replyId:ID!
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
        likeIds:ID!
    };
    ```

# guest api - question tab - 질문 댓글 좋아요 취소

-   프로토콜: websocket
-   req json scheme

    ```javascript
    const req = {
        target:"questionReplyLike",
        reqType: "delete",
        data: {
            likesId:ID!
        }
    };
    ```

    QUETION_REPLY_LIKE/DELETE
    question_reply_like/delete

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# guest api - setting - Guest 프로필 변경

-   프로토콜: HTTP/graphQL - mutation
-   req scheme

    ```javascript
    const mutation = {
            userId:ID!,
            eventId:ID!????,
            userName:String!,
            email:String!,
            companyName:String!
        }
    };
    ```

# guest api - setting - Guest 로그아웃

-   프로토콜: HTTP/REST??? - post
    ```javascript
    const post = {
            userId:ID!,
            eventId:ID!????,
        }
    };
    ```

# guest api - poll tab - 투표 하기

-   websocket
-   req json scheme

    ```javascript
    const req = {
        target:"vote",
        reqType: "create",
        data: {
            candidateId:ID!
            userId:ID!,
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
        voteId:ID!
    };
    ```

# guest api - poll tab - 투표 취소하기

-   websocket
-   req json scheme

    ```javascript
    const req = {
        target:"vote",
        reqType: "delete",
        data: {
            voteId:ID!
        }
    };
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# guest api - event 정보

-   HTTP/graphQL
-   query scheme

    ```javascript
    const queryScheme = {
        eventName: String,
        startDate: Date!,
        endDate: Date!,
        hashTags: [...String]!,
        eventLink: String,
        eventCode: String,
        allowReply: Boolean,
        anonymousReply: Boolean,
        closeQuestion: Boolean,
        showPollsNum: Boolean,
        showPollResultAsRate: Boolean,
    }
    ```

# host api - 이벤트 설정 저장

-   HTTP/graphQL - mutation

    ```javascript
    const queryScheme = {
        hostId:ID!,
        eventName: String!,
        startDate: Date!,
        endDate: Date!,
        hashTags: [...String]!,
        eventLink: String,
        eventCode: String,
        allowReply: Boolean,
        anonymousReply: Boolean,
        closeQuestion: Boolean,
        showPollsNum: Boolean,
        showPollResultAsRate: Boolean,
    }
    ```

# host api - host 유저 설정 저장

    -   보류

# host api - host 유저 로그아웃

-   HTTP/REST like
-   method : POST

```javascript
const req = {
    hostId:ID!
}
```

# host api - 이벤트 탭 - 이벤트 생성

-   http/graphql - mutation
-   scheme

    ```javascript
    const scheme = {
        hostId:ID!
        eventName: String!,
        startDate: Date!,
        endDate: Date!,
        hashTags: [...String],
    };
    ```

# host api - 질문 완료 하기

-   websocket
-   req json scheme

    ```javascript
    const req = {
        target:"question",
        reqType: "update",
        data:{
            questionId:ID!
        }
    }
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# host api - 질문 검열 pass/reject

-   websocket
-   req json scheme

    ```javascript
    const req = {
        target:"question",
        reqType: "update",
        data:{
            questionId:ID!
            status:oneof(["pass", "reject"])
        }
    }
    ```

-   res json scheme

    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# host api - 질문 하이라이트 및 하이라이트 취소

-   websocket
-   req json scheme

    ```javascript
    const req = {
        target:"question",
        reqType: "update",
        data:{
            questionId:ID!
            isStared:Boolean!
        }
    }
    ```

-   res json scheme

    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# host 질문 실시간 fetching

    guest 와 동일

# host api 질문 수정

    guest 와 동일

# host api 질문 삭제

    guest 와 동일

# host api 투표 생성

-   websocket
-   req json scheme

    ```javascript
    const req = {
        target:"poll",
        reqType: "create",
        data:{
            pollName:String!
            PollType:String!
            selectionType: String!,
            allowDuplication: Boolean!,
            pollDate: Date!,
        }
    }
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
        pollId: ID!
    };
    ```

# host api - 투표 시작 / 종료 / 재시작

-   websocket
-   req json scheme

    ```javascript
    const req = {
        target:"poll",
        reqType: "update",
        data:{
            isActive: Boolean!
        }
    }
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
        pollId: ID!
    };
    ```

# host api - 투표 삭제

-   websocket
-   req json scheme

    ```javascript
    const req = {
        target:"poll",
        reqType: "delete",
        data:{
            pollId:ID!
        }
    }
    ```

-   res json scheme
    ```javascript
    const res = {
        status: oneof(["success", "fail"]),
        errorReason: String,
    };
    ```

# host api - 과거 기록탭 - 전체 조회

-   http/graphQL - query

```javascript
const query = {};
```

# host api - 통계 탭 - 통계 검색 조회 ???

-   http/graphQL - query

```javascript
const query = {
    hashTag:String!,
    eventName:String!,
    eventCode:String!
};
```

# host api - 통계 탭 - 이벤트 별 질문 조회

-   http/graphQL - query

```javascript
const query = {
    eventId:ID!
};
```

# host api - 통계 탭 - 이벤트 별 투표 결과 조회

-   http/graphQL - query

```javascript
const query = {
    eventId:ID!
};
```

# host api - 통계 탭 - 통계 정보 익스포트 시키기

-   http/graphQL - query

```javascript
const query = {
    eventID:[ID]!
};
```

# data types - question

```javascript
const question = {
    id: ID,
    eventId: ID,
    userName: String,
    guestId: ID,
    hostId: ID?,
    date: Date,
    question: String,
    isAnonymous: Boolean,
    status: String,
    isStared: Boolean,
    isShowEditButton: Boolean,
    isLike: Boolean,
    likeCount: Number,
    emoji:[emoji],
    reply:[reply]
}
```

# data types - emoji

```javascript
const emoji ={
    id:ID,
    name:String,
    count:Number,
    didIPicked:Boolean
    questionId:ID,
    userId:ID
}
```

# data types - reply

```javascript
const reply = {
    id:ID,
    userId:ID
    questionId:ID
    contents:ID
    emojis : [emoji]
    likes: [likes]
    date:Date
}

```

# data types - event

```javascript
const event = {
    id:ID
    eventName: String,
	startDate: Date,
	endDate: Date,
	hashTags: ["부스트캠프", "자바스크립트"],
	eventLink: String,
	eventCode: String,
    allowReply: true,
	anonymousReply: false,
	closeQuestion: false,
	showPollsNum: true,
	showPollResultAsRate: false,
};

```

# data types - polls

```javascript
// poll 데이터
const NItemPoll =
    {
        pollId: ID!,
        pollName: String,
        pollType: oneof(["NItems", "rating"]),
        selectionType: oneof(["text", "date"]),
        allowDuplication: Boolean,
        pollDate: Date,
        isActive: Boolean,
        totalVoters: Number,
        candidates: [candadiate],
    }

const ratingPoll =   {
        pollId: ID!,
        pollName: "마스터 강의 평가",
        pollType: "rating",
        allowDuplication: Boolean,
        pollDate: Date,
        isActive: Boolean,
        totalVoters: Number,
        maxStars: Number,
        rating: Number,
        didIRated:Boolean,
        ],
    },

```

# data types - candadate

```javascript
const candidate = {
    id: ID,
    cadidateOrder: Number,
    title: String,
    numberOfvoters: Number,
    didIvoted: Boolean,
};
```

# data types - vote

```javascript
const vote = {
    id:ID,
    guestId:ID
    candidate:ID
}
```

# data types - likes

```javascript
const likes = {
    id: ID ? questionId : ID,
    guestId: ID,
};
```

# data types - hashTag

```javascript
const hashTag = {
    id:ID,
    eventId:ID
    name:String

}
```

# socket.io CORS 설정

socket.io CORS 통과 되도록 설정

# react side socket io

-  [*] 초기화 코드 basecode
-  [*] handling interface 설계 basecode

# socket io server base code

-   name space & room id = eventcode 로 통일
-   emit event name = `${target}_${reqType}`
-   ex) question_reply_like/delete

*   [*] 서버 start &빌드 스크립트 넣기
*   [*] express 서버와 분리
*   핸들러 부분 클로저료 래핑 하기
*   핸들러별 폴더 및 파일 분리
*   로깅되어야함
*   room별로 서버 보내주는 코드 추상화 시키기
*   name space server DB event table 과 동기화