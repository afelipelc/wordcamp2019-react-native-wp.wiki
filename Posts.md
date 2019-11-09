import React, { useState, useEffect } from 'react';
import {
    ScrollView,
    StyleSheet,
    View,
    Text,
  } from 'react-native';

  import axios from 'axios';
  import Post from './Post';

  import theme from '../theme';

const Posts = ({ mode }) => {
    const [posts, setPosts] = useState([]);
    
    useEffect(() => {
        axios.get('https://cbc9b778.ngrok.io/wp-json/wp/v2/posts')
        .then((res) => {
            setPosts(res.data);
            console.log(res.data);
            
        });
    }, []);

    const renderPosts = () => {
        return posts.map((post) => {
            return <Post
                key={post.id}
                title={post.title}
                content={post.content}
            />;
        });
    };
    
    const noPosts = () => {
        if(!posts.length){
            return <Text>Ningún Post</Text>
        }
        return null;
    };

    return (
        <ScrollView
            style={[styles.container, (mode === 'dark' ? theme.darkMode : theme.ligtMode)]}
            contentContainerStyle={styles.contentContainer}>
            <View>
                {renderPosts()}
                {noPosts()}
            </View>
        </ScrollView>
    );
};

Posts.defaultProps = {
    mode: 'light',
};

export default Posts;

const styles = StyleSheet.create({
    container: {
      flex: 1,
      backgroundColor: '#fff',
    },
    welcomeContainer: {
        alignItems: 'center',
        marginTop: 10,
        marginBottom: 20,
    },
    contentContainer: {
        paddingTop: 30,
    },
    welcomeImage: {
        width: 152,
        height: 152,
        resizeMode: 'contain',
        marginTop: 3,
        marginLeft: -10,
    },
    codeHighlightText: {
        margin: 32,
        fontSize: 48,
    },
    title: {
        fontSize: 48,
    },
    content: {
        fontSize: 32,
    },
});
