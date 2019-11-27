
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