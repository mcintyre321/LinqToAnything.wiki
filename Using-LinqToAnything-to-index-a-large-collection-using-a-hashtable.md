```cs
 public static void CrunchNumbers()
        {
            var users= CsvHelper.ReadCsv<User>("users.csv")).ToArray().AsQueryable()
                .IndexOn(u => u.UserId);
            var friendShips = CsvHelper.ReadCsv<Friendship>("friendships.csv")).ToArray()
                .AsQueryable()
                .IndexOn(u => u.UserId);

            var joined=
                from user in users
                let friends = friendships.Where(fs => fs.UserId == fs.FriendUserId)
                    .Select(fs => users.Where(u => u.UserId == fs.UserId).Single()).ToArray() 
                select new { user, friends};

            Console.WriteLine(DateTime.Now);
            var agg = joined.ToArray();
            Console.WriteLine(DateTime.Now);
        }


 public static class IndexOnColumnExtension
    {
        public static IQueryable<T> IndexOn<T, TKey>(this IQueryable<T> items, Expression<Func<T, TKey>> propertySelectorExp)
        {
            var memberAccess = (MemberExpression) propertySelectorExp.Body;
            var memberName = memberAccess.Member.Name;
            var lambda = propertySelectorExp.Compile();
            var lookup = items.ToLookup(lambda, t => t);
            return new DelegateQueryable<T>(qi =>
            {
                var whereClause =
                    qi.Clauses.OfType<Where>()
                        .FirstOrDefault(c => c.PropertyName == memberName && c.Operator == "Equal");
                if (whereClause != null)
                {
                    var filteredItems = lookup[(TKey) whereClause.Value].AsQueryable();
                    qi.Clauses = qi.Clauses.Except(new[] {whereClause});
                    return qi.ApplyTo(filteredItems);
                }
                return qi.ApplyTo(items);
            });
        }
    }

```