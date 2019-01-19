using System;
import amazon.DynamoDb;

public datastruct Article {
  DateTime date;
  String Title
  String? Content;
  Number NumberOfWords;
}

public interface IFeedEngine
{
   async void Post(Article article);
   async Enumerable<Article> ListArticles()
}

public module FeedEngine: IFeedEngine 
{
   using IDynamodDB dynamodb; // Automatic IoC
   using WordCounter wordCounter;

   async void Post(Article article)
   {
      if (article.Content != null)
      {
        article.NumberOfWord = wordCounter.countWords(article.Content);
      }
      await dynamodb.save<Article>();
   }

   async Enumerable<Article> ListArticles()
   {
       dynamoDb db = new dynamoDB();
       return await try db.ReadAll() 
                    else return Array<Article>(1){ 
                                                  {Date = DateTime.Now, 
                                                   Title ="Evil Cat 3000"
                                                    Content = "",
                                                    NumberOfWords =0
                                                    }};
   }
}

private class WordCounter
{
   int CountWords(String s)
   {
     return s.Chars.Sum( => $ == " ");
   }
}
