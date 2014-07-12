    public static class DBGenericActions
    {
        
            public static void UpdateEntity<T>(T entity) where T : class
            {

                using (var db = new myDB())
                {
                   db.Update<T>(entity);

                }
            }

            public static object InsertEntity<T>(T entity) where T : class
            {

                using (var db = new myDB())
                {
                   return db.InsertWithIdentity<T>(entity);

                }
            }

            public static void DeleteEntity<T>(T entity) where T : class
            {

                using (var db = new myDB())
                {
                    db.Delete<T>(entity);

                }
            }

            public static List<T> GetAllFromEntity<T>() where T : class
            {
                
                using (var db = new myDB())
                {
                    return db.GetTable<T>().ToList();

                }
            }
            
            /// <summary>
            /// 
            /// </summary>
            /// <typeparam name="T">linqToDb Table mapped</typeparam>
            /// <param name="pk"> Have to be of the same type of primary key atribute of T table mapped</param>
            /// <returns>T linqToDb mapped class</returns>
            public static T GetEntityById<T>(object pk) where T : class
            {
                
                using (var db = new myDB())
                {
                    var pkName =  typeof(T).GetProperties().Where(prop => prop.GetCustomAttributes(typeof(LinqToDB.Mapping.PrimaryKeyAttribute), false).Count() > 0).First();
                    var expression = SimpleComparison<T>(pkName.Name, pk);
                    return db.GetTable<T>().Where<T>(expression).FirstOrDefault();

                }


            }

            public static Func<T, bool> SimpleComparison<T>(string property, object value)
                {
	                var type = typeof (T);
	                var pe = Expression.Parameter(type, "p");
	                var propertyReference = Expression.Property(pe, property);
	                var constantReference = Expression.Constant(value);
	                return Expression.Lambda<Func<T, bool>>
		                (Expression.Equal(propertyReference, constantReference),
		                new[] { pe }).Compile();
                }
        
           
        
    }
}
