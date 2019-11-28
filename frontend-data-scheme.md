
# data types - question
## updated 
- 2019-11-27 by hkwon
- 2019-11-28 by teihong93

```javascript
const question = {
    id: ID,
    eventId: ID,
    userName: String, ==> join 으로 가져옴
    guestId: ID,
    hostId: ID?,
    date: Date,
    question: String,
    isAnonymous: Boolean, ==> Guest table에 추가함
    status: String, ==> Question table에 "state" 로 저장되어 있으므로 code에서도 state 로 변경함
    isStared: Boolean, ==> Question table에 추가함
    isShowEditButton: Boolean, ==> join 으로 가져옴
    isLike: Boolean, ==> join 으로 가져옴
    likeCount: Number, ==> join 으로 가져옴
    emoji:[emoji],
    reply:[reply]
}
```
graphQl 구현체
```graphQl
type Question {
	id: Int!
	eventId: Int!
	guestName: String!
	guestUuid: ID!
	date: String!
	content: String!
	isAnonymous: Boolean!
	state: String!
	isStared: Boolean!
	isLike: Boolean!
	likeCount: Int!
	emojis: [Emoji]!
	replies: [Question]!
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
graphQl 구현체
``` graphQl
type Emoji {
	id: Int!
	emojiName: String!
	count: Int!
	questionId: Int!
	guestId: ID!
	didIPicked: Boolean!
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