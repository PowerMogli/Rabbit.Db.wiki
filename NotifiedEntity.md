# Info
The [NotifiedEntity](https://github.com/PowerMogli/RabbitDB/blob/master/src/RabbitDB.Entity/Entity/NotifiedEntity.cs) class gives you some advantages over simple POCO classes and over the standard [[Entity]] class.

# Advantages
* All advantages you get from [[Entity]]
* Much faster change tracking (in interaction with INotifyPropertyChanged)

# Usage
```csharp
[Table("Posts")]
    class Post : NotifiedEntity
    {
        private int _id;
        public int Id
        {
            get { return _id; }
            set
            {
                SetProperty(() => Id, ref _id, value);
            }
        }

        private int _authorId;
        public int AuthorId
        {
            get { return _authorId; }
            set
            {
                SetProperty(() => AuthorId, ref _authorId, value);
            }
        }

        private string _title;
        public string Title
        {
            get { return _title; }
            set
            {
                SetProperty(() => Title, ref _title, value);
            }
        }

        private DateTime _createdOn;
        public DateTime CreatedOn
        {
            get { return _createdOn; }
            set
            {
                SetProperty(() => CreatedOn, ref _createdOn, value);
            }
        }

        private PostType _type;
        public PostType Type
        {
            get { return _type; }
            set
            {
                SetProperty(() => Type, ref _type, value);
            }
        }

        private int? _topicId;
        public int? TopicId
        {
            get { return _topicId; }
            set
            {
                SetProperty(() => TopicId, ref _topicId, value);
            }
        }

        private bool _isActive;
        public bool IsActive
        {
            get { return _isActive; }
            set
            {
                SetProperty(() => IsActive, ref _isActive, value);
            }
        }
    }
```

## Operations
See [[Entity]]