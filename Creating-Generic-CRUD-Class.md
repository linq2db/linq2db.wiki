public static class DBGenericActions
    {
        
            public static void UpdateEntity<T>(T entity) where T : class
            {

                using (var db = new nassif_devDB())
                {
                   db.Update<T>(entity);

                }
            }

            public static object InsertEntity<T>(T entity) where T : class
            {

                using (var db = new nassif_devDB())
                {
                   return db.InsertWithIdentity<T>(entity);

                }
            }

            public static void DeleteEntity<T>(T entity) where T : class
            {

                using (var db = new nassif_devDB())
                {
                    db.Delete<T>(entity);

                }
            }

            public static List<T> GetAllFromEntity<T>() where T : class
            {

                using (var db = new nassif_devDB())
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
                
                using (var db = new nassif_devDB())
                {
                    var pkName =  typeof(T).GetProperties().Where(prop => prop.GetCustomAttributes(typeof(LinqToDB.Mapping.PrimaryKeyAttribute), false).Count() > 0).First();
                    var expression = ExpressionConversion<T>(entity => entity.FindDinamic<T>(pkName.Name, pk));
                    return db.GetTable<T>().Where<T>(expression).FirstOrDefault();

                }


            } 
            public static T GetEntityById<T>(object pk) where T : class
            {
                
                using (var db = new nassif_devDB())
                {
                    var pkName =  typeof(T).GetProperties().Where(prop => prop.GetCustomAttributes(typeof(LinqToDB.Mapping.PrimaryKeyAttribute), false).Count() > 0).First();
                    var expression = ExpressionConversion<T>(entity => entity.FindDinamic<T>(pkName.Name, pk));
                    return db.GetTable<T>().Where<T>(expression).FirstOrDefault();

                }


            } 
        
            private static Func<T, bool> ExpressionConversion<T>(Expression<Func<T, bool>> expression)
            {
                Expression<Func<T, bool>> g = obj => expression.Compile().Invoke(obj);
                return g.Compile();
            }
        
    }

public static class GenericExtensionFunctions    {
        
        
        public static bool FindDinamic<T>(this T entity, string pkName, object pkValue) where T : class
        {
            var result = false;

            var propT = entity.GetType().GetProperty(pkName);

            if (propT != null)
            {
                var value = propT.GetValue(entity, null);
                result = value.Equals(pkValue);
            }

            return result;
        } 
}