 public static class IndexOnColumnExtension
    {
        public static IQueryable<T> IndexOnColumn<T, TKey>(this IQueryable<T> items, Expression<Func<T, TKey>> propertySelectorExp)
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