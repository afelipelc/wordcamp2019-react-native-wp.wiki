import React from 'react';
import {
    StyleSheet,
    Text,
    View,
  } from 'react-native';

const Post = ({ title, content }) => {
    return (
        <View>
            <Text style={styles.title}>{title || 'No title'}</Text>
            <Text style={styles.content}>{content || 'No content'}</Text>
        </View>
    );
};

export default Post;

const styles = StyleSheet.create({
    title: {
        fontSize: 48,
    },
    content: {
        fontSize: 32,
    },
});